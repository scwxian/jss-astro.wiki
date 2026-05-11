
How user data is stored, accessed, and secured. 

**Security philosophy**:
> **PII (email, address, delivery method) is stored via Astro Sessions — HttpOnly cookie, KV-backed. NEVER in `localStorage` or any client-accessible store.**

The boilerplate practices these hard architectural boundaries:
- Client-side JS **cannot** read the session cookie (HttpOnly)
- Cart data in localStorage is non-sensitive (SKUs, quantities)
- Checkout form pre-fills from session via server action
- Zod validation on read + automatic session destruction on corrupt data

## Astro Sessions

Configured in `astro.config.mjs`:

```js
session: {
  cookie: {
    name: "yoursite-session",  // Customize per store
    secure: true,               // HTTPS only
    httpOnly: true,             // Not accessible via JS
    sameSite: "lax",           // CSRF protection
  },
  ttl: 15552000, // 180 days in seconds
},
```

The `@astrojs/cloudflare` adapter stores session data in the `SESSION` KV namespace. Each session is a KV entry keyed by the session cookie value.

```
Browser request → Cookie: yoursite-session=abc123
  → Worker reads cookie → KV.get("abc123")
  → Available via context.session in Astro Actions
```

## Data model

### Shared schemas

**File**: `src/features/shared/shared.model.ts`

```ts
export const emailSchema = z.string().trim().pipe(z.email("Invalid email address"));
export const deliveryMethodSchema = z.enum(["ship", "pickup"]);
export const saveInfoSchema = z.boolean().optional().default(false);
```

Three schemas reused across multiple features: `emailSchema` (validated email), `deliveryMethodSchema` (ship or pickup only), and `saveInfoSchema` (user opt-in flag).

### Address schema

**File**: `src/features/users/user.model.ts`

```ts
export const addressSchema = z.object({
  firstName:  z.string().min(3, "First name is required"),
  lastName:   z.string().optional(),
  company:    z.string().optional(),
  street1:    z.string().min(5, "Address must be at least 5 characters"),
  street2:    z.string().optional(),
  city:       z.string().min(2, "City must be at least 2 characters"),
  postalCode: z.string().min(3).max(12).regex(/^[a-zA-Z0-9][a-zA-Z0-9\s-]*[a-zA-Z0-9]$/),
  state:      z.string().min(1, "State is required"),
  country:    z.string().default("MY"),
  phone:      z.string().regex(/^\d{8,15}$/, "Phone must be 8-15 digits"),
});
```

Phone is inside the address schema, not at the top level. Country defaults to *Malaysia* — change this for your store to where most of your customers would be located. Postal code enforces 3-12 chars with a regex that rejects leading/trailing spaces or hyphens.

### User session schema

```ts
export const userSessionSchema = z
  .object({
    email:          emailSchema,
    deliveryMethod: deliveryMethodSchema,
    shipping:       addressSchema,
    sameAsShipping: z.boolean(),
    billing:        addressSchema,
  })
  .strict();
```

Both `shipping` and `billing` are full `addressSchema` objects — `sameAsShipping` is a boolean flag for when they're identical (the billing form mirrors the shipping fields). `.strict()` prevents unknown properties from being injected into the session — if a malicious or buggy client sends extra fields, Zod rejects the entire object.

> [!NOTE]
> **`shipping` and `billing` Address Mirroring**: By default, if a user has `sameAsShipping` as `true`, or if they select `pickup` in the `deliveryMethod` toggle during checkout, the current system will duplicate their addresses such that `shipping` and `billing` Addresses will be exactly the same. 
>
> The only time this doesn't happen is if the user has `sameAsShipping` as `false` and `deliveryMethod` is `ship`, then the user would have filled both forms with different details, so no mirroring happens, the form data is stored as-is. 
>
> The logic behind this implementation is so that the user session data is always complete for checkout purposes.

### What's stored

| Field | Type | Description |
|-------|------|-------------|
| `email` | `z.string().email()` | User's email address |
| `deliveryMethod` | `"ship"` or `"pickup"` | How the order is delivered |
| `shipping` | `addressSchema` | Shipping address (10 fields — see above) |
| `sameAsShipping` | `boolean` | Billing matches shipping |
| `billing` | `addressSchema` | Billing address (same shape as shipping) |


## Session operations

### Save user (`save-user.ts`)

**File**: `src/features/users/save-user.ts`

```ts
export const saveUserSession = async (
  saveInfo: boolean,
  userData: UserSessionData,
  session: ActionAPIContext["session"],
) => {
  if (!session) throw new Error("Astro Session API is not available in this context.");

  if (saveInfo) {
    await session.set("user", userData);
  } else {
    const existingSession = await session.get("user");
    if (existingSession) {
      await session.destroy();
    }
  }
};
```

Called by the `checkout.orchestrator.ts` at Step 2: Track B the moment they click "Continue to Payment" button: 
* If the user checked the "save my info" checkbox, thus `true`, their data persists for 180 days.
* If the checkbox is `false`, it checks for any existing session data. 
    * If none, no action is taken (no save).
    * If yes, it's destroyed immediately.

> [!IMPORTANT]
> `session.destroy()` wipes **every** key in the session. If you store non-PII data in the session (`cartReference`, `lastVisited` `timestamp`, etc), it's gone too. Keep that in mind when adding session keys outside the `"user"` key.
>
> If you want to retain session data for some other purpose, you will have to modify this implementation or work your implementation around this limitation.

### Get user (`get-user.ts`)

**File**: `src/features/users/get-user.ts`

```ts
export const getUser = defineAction({
  accept: "json",
  input: z.void(),
  handler: async (_input, context) => {
    if (!context.session) throw new ActionError({ code: "NOT_FOUND", ... });
    const sessionData = await context.session.get("user");
    if (!sessionData) throw new ActionError({ code: "NOT_FOUND", ... });

    const result = userSessionSchema.safeParse(sessionData);
    if (!result.success) {
      await context.session.destroy();
      throw new ActionError({ code: "NOT_FOUND", ... });
    }

    return { success: true, data: result.data };
  },
});
```

This action does more than fetch — it validates. If the session data passes Zod `safeParse`, it returns `{ success: true, data: UserSessionData }`. If validation fails (corrupt KV data, schema change, malicious write), the entire session is destroyed and an error is thrown.

Used by checkout forms to pre-fill saved address data. Called from the client:

```ts
const { data } = await actions.getUser();
if (data?.success) {
  form.email.value = data.data.email;
  // pre-fill shipping, billing, delivery method...
}
```

---

## Key files

| File | Purpose |
|------|---------|
| `users/user.model.ts` | `userSessionSchema`, `addressSchema`, types |
| `users/save-user.ts` | `saveUserSession` — writes or destroys session |
| `users/get-user.ts` | `getUser` action — Zod-validated session read |
| `shared/shared.model.ts` | `emailSchema`, `deliveryMethodSchema`, `saveInfoSchema` |
| `astro.config.mjs` | Session cookie configuration |


## Next: [[UI Components and Overlays]]
