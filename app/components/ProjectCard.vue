<script setup lang="ts">
defineProps<{
    title: string;
    slug: string;
}>();
</script>

<template>
    <div>
        <h3>{{ title }}</h3>
        <NuxtLink :to="`/projects/${slug}`">View Project</NuxtLink>
    </div>
</template>