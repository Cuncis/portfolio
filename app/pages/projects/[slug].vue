<script setup lang="ts">
const route = useRoute();
const slug = route.params.slug as string;
</script>

<template>
    <div>
        <h1>Project: {{ slug }}</h1>
    </div>
</template>