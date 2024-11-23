<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Checking suspicious avatars</h1>
    <p>A toolkit page for moderators handling sock puppets and scam accounts.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Check your forum's rules before acting on a match.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
