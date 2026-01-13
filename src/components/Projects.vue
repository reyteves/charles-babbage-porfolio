<template>
    <section class="pb-5" id="projects">
        <h1 class="mt-5 mb-5 pb-4 text-center">My Projects</h1>
        <div v-for="(chunk, index) in chunkProjects" :key="index" class="row justify-content-center mb-4">
            <div v-for="project in chunk" :key="project.id" class="col-12 col-md-4 col-lg-3 mb-4">
                <ProjectCard :project="project" />
            </div>
        </div>
    </section>
</template>

<script setup>
import { computed } from 'vue';
import ProjectCard from './ProjectCard.vue';
import projects from '../data/projects.json';

const chunkSize = 3;

const chunkProjects = computed(() => {
    const chunks = [];
    for (let i = 0; i < projects.length; i += chunkSize) {
        chunks.push(projects.slice(i, i + chunkSize));
    }
    return chunks;
});
</script>