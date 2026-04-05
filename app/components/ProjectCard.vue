<template>
    <NuxtLink :to="`project/${id}`" class="card">
        <h3>{{ title }}</h3>
        <p class="desc">{{ description }}</p>

        <div class="tech">
            <span v-for="tech in techStack" :key="tech">
                {{ tech }}
            </span>
        </div>
    </NuxtLink>
</template>

<script setup>
defineProps({
    id: Number,
    title: String,
    description: String,
    techStack: Array
})
</script>

<style scoped>
.card{
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 12px;
    margin-top: 20px;
    transition: 0.2s;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
    background: #fff;

}
.card:hover{
    transform: translateY(-8px);
    box-shadow: 0 8px 10px rgba(0, 0, 0, 0.08);
}
.desc{
    margin: 10px 0;
    color: #666;
}
.tech span{
    display: inline-block;
    margin-right: 6px;
    font-size: 12px;
    background: #f2f2f2;
    padding: 4px 8px;
    border-radius: 6px;
}
</style>