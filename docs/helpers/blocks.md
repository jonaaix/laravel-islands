# Blocks

Whole screens built from the helpers. A block draws and collects; talking to the server stays with the caller, so the
same block works behind an island controller, an Inertia form or any API.

## `SignInPanel`

A sign-in card: providers first, email and password folded beneath them, then the authenticator or recovery code.
Without a `#providers` slot the email and password form shows right away.

```vue
<script setup>
import { ref } from 'vue';
import { SignInPanel } from '@aaix/laravel-islands/vue/helpers';

const step = ref('credentials');
const busy = ref(false);
const error = ref('');

async function signIn({ email, password }) {
    // POST, then: step.value = 'two-factor', or redirect, or error.value = '…'
}

async function confirm({ code, recovery, remember }) {
    // POST, then redirect, or error.value = '…'
}
</script>

<template>
    <SignInPanel
        v-model:step="step"
        :busy="busy"
        :error="error"
        rememberable
        :labels="{ remember: t('Remember this device for :days days', { days: 30 }) }"
        @password="signIn"
        @code="confirm"
        @change-method="error = ''"
    >
        <template #brand><img :src="logoUrl" alt="" class="size-10" /> Acme</template>
        <template #providers><Button tone="cta" size="lg" full-width :href="googleUrl">{{ t('Sign in with Google') }}</Button></template>
        <template #aside><img :src="photoUrl" alt="" class="absolute inset-0 h-full w-full object-cover" /></template>
    </SignInPanel>
</template>
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `step` | `'credentials'` | `credentials` · `two-factor`; bound with `v-model:step`. The back button sets it to `credentials`, the caller moves it forward. |
| `busy` | `false` | Spins the submit button while the caller waits. |
| `error` | `''` | A sentence in a danger `Alert` under the form. |
| `recoverable` | `true` | Offers a recovery code in place of the authenticator code. |
| `rememberable` | `false` | A checkbox beside the code, ticked by default. |
| `passwordIcon`, `backIcon` | `null` | Icons from your set on the password toggle and the back button. |
| `labels` | English | `title`, `description`, `divider`, `passwordToggle`, `email`, `password`, `submit`, `twoFactorTitle`, `codeDescription`, `recoveryDescription`, `code`, `recoveryCode`, `remember`, `confirm`, `back`, `useRecoveryCode`, `useAuthenticator`. |

Events: `password` with `{ email, password }`, `code` with `{ code, recovery, remember }`, `change-method` when the
person opens the password form, switches between authenticator and recovery code — the moment to clear an error.
Entering the code step clears the password field; every step change clears the code.

Slots: `#brand` above the title, `#providers` for sign-in buttons, `#aside` for the picture beside the form from `lg`
up — without it the card narrows to the form. The page around the card, its background included, is yours.
