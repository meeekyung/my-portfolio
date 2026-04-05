<template>
  <div>
    <Header />

    <section class="main">
      <h2>안녕하세요👋</h2>
      <p>프론트엔드 개발자 해리입니다.</p>
      <p>
        Vue/Nuxt 기반 UI 개발과 JavaScript 인터랙션 구현 경험이 있으며, 금융 및 서비스 도메인에서
        다양한 프로젝트를 진행했습니다.
      </p>

      <section class="projects-section">
        <h2>Projects</h2>
        <section class="projects">
          <ProjectCard
            v-for="(project, index) in projects"
            :key="project.title"
            :id="index"
            :title="project.title"
            :description="project.description"
            :techStack="project.techStack"
          />
        </section>
      </section>
    </section>
  </div>
</template>

<script setup>
const projects = [
  {
    title: '금융 대시보드',
    description: 'Vue 기반 금융 서비스 대시보드 구현',
    techStack: ['Vue', 'Nuxt', 'SCSS'],
  },
  {
    title: '증권 서비스',
    description: '금융 서비스 UI 퍼블리싱',
    techStack: ['HTML', 'CSS', 'JQuery'],
  },
  {
    title: '카드사 서비스',
    description: '웹/모바일 UI 퍼블리싱',
    techStack: ['HTML', 'SCSS'],
  },
  {
    title: '병원 챗봇 & CRM',
    description: '상담 UI 및 관리자 화면 구현',
    techStack: ['HTML', 'CSS', 'JavaScript'],
  },
];
</script>

<style scoped>
.main {
  max-width: 1000px;
  margin: 0 auto;
  padding: 40px 20px;
}
h2 {
  font-size: 28px;
  margin-bottom: 10px;
  margin-top: 40px;
}
p {
  color: #666;
}
.projects-section {
  margin-top: 60px;
}
.projects {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}
</style>
