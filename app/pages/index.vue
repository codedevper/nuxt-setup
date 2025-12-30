<script lang="ts" setup>
import { useWebSocket } from "@vueuse/core";

definePageMeta({
  middleware: ["authenticated"],
});

const { user, clear: clearSession } = useUserSession();

async function logout() {
  await clearSession();
  await navigateTo("/auth/login");
}

// https:// vueuse.org/core/useWebSocket/
const { status, data, send, open, close } = useWebSocket("/ws/hello", {
  // disable during ssr
  immediate: false,
});

onMounted(open);
</script>

<template>
  <div>
    <div v-if="user">
      <h1>Welcome {{ user.email }}</h1>
      <div class="mt-4 flex flex-col gap-2">
        <p>Status: {{ status }}</p>
        <p>Data: {{ data }}</p>
        <div class="flex gap-2">
          <UButton @click="open"> Open </UButton>
          <UButton @click="close(1000, 'Closing')"> Close </UButton>
          <UButton @click="send('hello')"> Send </UButton>
        </div>
      </div>
      <button @click="logout">Logout</button>
    </div>
    <NuxtWelcome v-else />
  </div>
</template>

<style scoped>
/** */
</style>
