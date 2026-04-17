<script setup lang="ts">
const { projects } = useProjects()
</script>

<template>
    <div>
        <h1>Home</h1>

        <ProjectCard v-for="project in projects" :key="project.slug" :title="project.title" :slug="project.slug" />
    </div>
</template>