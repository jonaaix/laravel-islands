<script setup>
import { computed, nextTick, onMounted, ref, useSlots, watch } from 'vue';
import Alert from './Alert.vue';
import Button from './Button.vue';
import Checkbox from './Checkbox.vue';
import ChevronDownIcon from './ChevronDownIcon.vue';
import FormField from './FormField.vue';
import Icon from './Icon.vue';
import Separator from './Separator.vue';
import TextField from './TextField.vue';

/**
 * A sign-in card: providers first, email and password folded beneath them, then the authenticator or recovery code.
 * It collects what the person types and emits it — sending it, and moving to the next step, is the caller's.
 */
const props = defineProps({
    /** `credentials` · `two-factor`; bound with `v-model:step`. */
    step: { type: String, default: 'credentials' },
    /** Spins the submit button while the caller waits for an answer. */
    busy: { type: Boolean, default: false },
    error: { type: String, default: '' },
    /** Offers a recovery code in place of the authenticator code. */
    recoverable: { type: Boolean, default: true },
    /** Offers to remember the device beside the code; the box starts ticked. */
    rememberable: { type: Boolean, default: false },
    /** An icon from your icon set on the email and password toggle. */
    passwordIcon: { type: String, default: null },
    /** An icon from your icon set on the back button. */
    backIcon: { type: String, default: null },
    labels: { type: Object, default: () => ({}) },
});

const emit = defineEmits(['update:step', 'password', 'code', 'change-method']);

const slots = useSlots();

const text = computed(() => ({
    title: 'Sign in',
    description: '',
    divider: 'Or continue with',
    passwordToggle: 'Email and password',
    email: 'Email address',
    password: 'Password',
    submit: 'Sign in',
    twoFactorTitle: 'Two-factor authentication',
    codeDescription: 'Enter the 6-digit code from your authenticator app.',
    recoveryDescription: 'Enter one of your recovery codes.',
    code: 'Code',
    recoveryCode: 'Recovery code',
    remember: 'Remember this device',
    confirm: 'Confirm sign in',
    back: 'Back',
    useRecoveryCode: 'Use a recovery code',
    useAuthenticator: 'Use the authenticator app',
    ...props.labels,
}));

const hasProviders = computed(() => Boolean(slots.providers));
const passwordOpen = ref(false);
const email = ref('');
const password = ref('');
const code = ref('');
const usesRecoveryCode = ref(false);
const remember = ref(true);

const emailField = ref(null);
const codeField = ref(null);

function focus(field) {
    nextTick(() => field.value?.focus());
}

onMounted(() => {
    if (props.step === 'two-factor') {
        focus(codeField);
    } else if (!hasProviders.value) {
        focus(emailField);
    }
});

watch(() => props.step, (step) => {
    code.value = '';
    usesRecoveryCode.value = false;

    if (step === 'two-factor') {
        password.value = '';
        focus(codeField);
    }
});

function togglePassword() {
    passwordOpen.value = !passwordOpen.value;
    emit('change-method');

    if (passwordOpen.value) {
        focus(emailField);
    }
}

function toggleRecoveryCode() {
    usesRecoveryCode.value = !usesRecoveryCode.value;
    code.value = '';
    emit('change-method');
    focus(codeField);
}

function submitPassword() {
    emit('password', { email: email.value, password: password.value });
}

function submitCode() {
    emit('code', { code: code.value.trim(), recovery: usesRecoveryCode.value, remember: props.rememberable && remember.value });
}
</script>

<template>
    <section
        class="il-sign-in-panel relative mx-auto w-full overflow-hidden rounded-[2rem] bg-white px-5 py-10 shadow-2xl shadow-black/40 ring-1 ring-il-neutral-200 sm:px-10 lg:py-12 dark:bg-il-neutral-950 dark:ring-white/10"
        :class="$slots.aside ? 'max-w-6xl' : 'max-w-lg'"
        :data-step="step"
    >
        <div aria-hidden="true" class="il-sign-in-panel__highlight absolute inset-x-[8%] top-0 h-px bg-gradient-to-r from-transparent via-il-primary-400/80 to-transparent dark:via-il-primary-400/90"></div>

        <div class="grid w-full items-center gap-10" :class="$slots.aside ? 'lg:grid-cols-2' : ''">
            <div class="flex justify-center" :class="$slots.aside ? 'lg:justify-start' : ''">
                <div class="il-sign-in-panel__form w-full max-w-md lg:px-2">
                    <div v-if="$slots.brand" class="il-sign-in-panel__brand mb-8 flex items-center gap-3">
                        <slot name="brand" />
                    </div>

                    <template v-if="step !== 'two-factor'">
                        <h1 class="il-sign-in-panel__title text-3xl font-bold tracking-tight text-il-neutral-950 dark:text-white">{{ text.title }}</h1>
                        <p v-if="text.description" class="il-sign-in-panel__description mt-2 text-sm text-il-neutral-500 dark:text-il-neutral-400">{{ text.description }}</p>

                        <template v-if="hasProviders">
                            <div class="il-sign-in-panel__providers mt-8 grid gap-3">
                                <slot name="providers" />
                            </div>

                            <div class="il-sign-in-panel__divider my-6 flex items-center gap-3 text-xs font-medium tracking-wide text-il-neutral-500 uppercase dark:text-il-neutral-400">
                                <Separator class="flex-1" />
                                {{ text.divider }}
                                <Separator class="flex-1" />
                            </div>

                            <Button tone="outlined" full-width :aria-expanded="passwordOpen" @click="togglePassword">
                                <template v-if="passwordIcon" #icon><Icon :name="passwordIcon" /></template>
                                {{ text.passwordToggle }}
                                <template #iconRight>
                                    <ChevronDownIcon class="transition-transform duration-350 motion-reduce:transition-none" :class="passwordOpen ? 'rotate-180' : ''" />
                                </template>
                            </Button>
                        </template>

                        <div
                            class="il-sign-in-panel__password grid transition-[grid-template-rows,opacity] duration-350 ease-[cubic-bezier(0.22,1,0.36,1)] motion-reduce:transition-none"
                            :class="[!hasProviders || passwordOpen ? 'grid-rows-[1fr] opacity-100' : 'grid-rows-[0fr] opacity-0', hasProviders ? '' : 'mt-8']"
                            :inert="hasProviders && !passwordOpen"
                        >
                            <div class="min-h-0 overflow-hidden">
                                <form class="space-y-4 px-0.5 pb-1" :class="hasProviders ? 'pt-4' : ''" @submit.prevent="submitPassword">
                                    <FormField :label="text.email">
                                        <TextField ref="emailField" v-model="email" type="email" shape="pill" autocomplete="username" required class="w-full px-4" />
                                    </FormField>
                                    <FormField :label="text.password">
                                        <TextField v-model="password" type="password" shape="pill" autocomplete="current-password" required class="w-full px-4" />
                                    </FormField>
                                    <Button type="submit" :tone="hasProviders ? 'secondary' : 'cta'" :size="hasProviders ? null : 'lg'" full-width :loading="busy">{{ text.submit }}</Button>
                                </form>
                            </div>
                        </div>
                    </template>

                    <template v-else>
                        <h1 class="il-sign-in-panel__title text-3xl font-bold tracking-tight text-il-neutral-950 dark:text-white">{{ text.twoFactorTitle }}</h1>
                        <p class="il-sign-in-panel__description mt-2 mb-8 text-sm text-il-neutral-500 dark:text-il-neutral-400">
                            {{ usesRecoveryCode ? text.recoveryDescription : text.codeDescription }}
                        </p>

                        <form class="space-y-4" @submit.prevent="submitCode">
                            <FormField :label="usesRecoveryCode ? text.recoveryCode : text.code">
                                <TextField
                                    ref="codeField"
                                    v-model="code"
                                    :inputmode="usesRecoveryCode ? 'text' : 'numeric'"
                                    :autocomplete="usesRecoveryCode ? 'off' : 'one-time-code'"
                                    :maxlength="usesRecoveryCode ? 64 : 6"
                                    required
                                    mono
                                    shape="pill"
                                    class="w-full px-4 tracking-widest"
                                />
                            </FormField>
                            <label v-if="rememberable" class="flex cursor-pointer items-center gap-2.5 text-sm text-il-neutral-700 dark:text-il-neutral-300">
                                <Checkbox v-model="remember" />
                                {{ text.remember }}
                            </label>
                            <Button type="submit" tone="cta" size="lg" full-width class="mt-2" :loading="busy">{{ text.confirm }}</Button>
                        </form>

                        <div class="mt-3 flex items-center justify-between text-sm">
                            <button
                                type="button"
                                class="flex h-9 cursor-pointer items-center gap-1.5 font-medium text-il-neutral-500 hover:text-il-neutral-800 dark:text-il-neutral-400 dark:hover:text-il-neutral-200"
                                @click="emit('update:step', 'credentials')"
                            >
                                <Icon v-if="backIcon" :name="backIcon" class="h-4 w-4" />
                                {{ text.back }}
                            </button>
                            <button
                                v-if="recoverable"
                                type="button"
                                class="h-9 cursor-pointer font-medium text-il-primary-600 hover:text-il-primary-500 dark:text-il-primary-400"
                                @click="toggleRecoveryCode"
                            >
                                {{ usesRecoveryCode ? text.useAuthenticator : text.useRecoveryCode }}
                            </button>
                        </div>
                    </template>

                    <Alert v-if="error" class="mt-6" tone="danger" :title="error" />
                </div>
            </div>

            <div v-if="$slots.aside" class="il-sign-in-panel__aside relative hidden h-[40rem] overflow-hidden rounded-[1.75rem] bg-il-neutral-900 shadow-2xl shadow-il-primary-950/20 ring-1 ring-black/5 lg:block dark:ring-white/10">
                <slot name="aside" />
            </div>
        </div>
    </section>
</template>
