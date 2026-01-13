<template>
    <div class="card h-100">
        <img :src="project.image" class="card-img-top" :alt="project.title">
        <div class="card-body d-flex flex-column">
            <h5 class="card-title">{{ project.title }}</h5>
            <p class="card-text flex-grow-1">
                {{ project.description }}
            </p>
        </div>
    </div>
</template>

<script setup>
defineProps({
    project: {
        type: Object,
        required: true
    }
});
</script>