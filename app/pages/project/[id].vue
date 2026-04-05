<script setup>
const route = useRoute();

const projects = [
  {
    title: '금융 대시보드',
    thumbnail: 'https://picsum.photos/1000/300?random=1',
    summary: '금융 데이터를 시각화한 대시보드 UI를 구현한 프로젝트',
    description: 'Vue 기반 금융 서비스 대시보드 구현',
    techStack: ['Vue', 'Nuxt', 'SCSS'],
    highlight: '복잡한 금융 데이터를 컴포넌트 구조로 분리하여 유지보수성을 개선',
    period: '2024.01 ~ 2024.06',
    contribution: '100%',
    role: '컴포넌트 구조 설계, 반응형 UI 구현, 상태 기반 화면 구성',
    detail:
      '자산 현황과 상품 정보를 확인할 수 있는 금융 서비스 대시보드를 구현했습니다. 공통 컴포넌트를 활용해 유지보수성을 높이고, 카드/리스트 UI를 구성했습니다.',
  },
  {
    title: '증권 서비스',
    thumbnail: 'https://picsum.photos/1000/300?random=2',
    summary: '금융 데이터를 시각화한 대시보드 UI를 구현한 프로젝트',
    description: '금융 서비스 UI 퍼블리싱',
    techStack: ['HTML', 'CSS', 'jQuery'],
    highlight: '이벤트/서비스 화면을 일관된 구조로 정리하여 유지보수성과 확장성을 개선',
    period: '2024.01 ~ 2024.06',
    contribution: '100%',
    role: '이벤트/서비스 화면 퍼블리싱, 반응형 대응, 유지보수',
    detail:
      '증권 서비스 화면 퍼블리싱을 담당하며 사용자 흐름을 고려한 UI를 구현했습니다. 실무 유지보수 과정에서 일관된 마크업과 스타일 구조를 유지하려고 했습니다.',
  },
  {
    title: '카드사 서비스',
    thumbnail: 'https://picsum.photos/1000/300?random=3',
    summary: '웹/모바일 카드 서비스 UI를 퍼블리싱한 프로젝트',
    description: '웹/모바일 UI 퍼블리싱',
    techStack: ['HTML', 'SCSS'],
    highlight: '다양한 해상도에서 깨지던 UI를 개선하여 모바일/PC 모두 대응 가능하도록 구현',
    period: '2024.01 ~ 2024.06',
    contribution: '100%',
    role: '웹/모바일 화면 퍼블리싱, UI 개선, 유지보수',
    detail:
      '카드사 웹/모바일 서비스 UI 퍼블리싱을 진행했습니다. 다양한 화면 해상도에 대응하고, 사용자 편의성을 고려한 구조로 작업했습니다.',
  },
  {
    title: '병원 챗봇 & CRM',
    thumbnail: 'https://picsum.photos/1000/300?random=4',
    summary: '병원 상담 UI와 CRM관리 화면을 퍼블리싱한 프로젝트',
    description: '상담 UI 및 관리자 화면 구현',
    techStack: ['HTML', 'CSS', 'JavaScript'],
    highlight: '상담/관리 화면의 정보 구조를 재정리하여 사용자가 빠르게 업무 처리 가능하도록 개선',
    period: '2024.01 ~ 2024.06',
    contribution: '100%',
    role: '챗봇 UI, 관리자 화면, 폼/리스트 UI 구현',
    detail:
      '병원 상담 챗봇과 CRM 관리 시스템 UI를 퍼블리싱했습니다. 사용자용 화면과 관리자용 화면을 모두 다루며 정보 구조와 사용 흐름을 고려해 구현했습니다.',
  },
];

const id = Number(route.params.id);
const project = projects[id];
</script>

<template>
  <section class="detail" v-if="project">
    <div class="thumbnail">
      <img :src="project.thumbnail" />
    </div>
    <h1>{{ project.title }}</h1>
    <p class="desc">{{ project.summary }}</p>
    <p class="desc">{{ project.description }}</p>

    <div class="tags">
      <span v-for="tech in project.techStack" :key="tech">
        {{ tech }}
      </span>
    </div>

    <div class="info-box highlight">
      <h2>핵심 작업</h2>
      <p>{{ project.highlight }}</p>
    </div>

    <div class="info-box">
      <h2>작업 기간</h2>
      <p>{{ project.period }}</p>
    </div>

    <div class="info-box">
      <h2>기여도</h2>
      <p>{{ project.contribution }}</p>
    </div>

    <div class="info-box">
      <h2>담당 역할</h2>
      <p>{{ project.role }}</p>
    </div>

    <div class="info-box">
      <h2>프로젝트 설명</h2>
      <p>{{ project.detail }}</p>
    </div>

    <NuxtLink to="/" class="back-link">←메인으로 돌아가기</NuxtLink>
  </section>

  <section v-else class="detail">
    <h1>프로젝트를 찾을 수 없습니다.</h1>
    <NuxtLink to="/" class="back-link">←메인으로 돌아가기</NuxtLink>
  </section>
</template>

<style scoped>
.detail {
  max-width: 1000px;
  margin: 0 auto;
  padding: 40px 20px;
}
.thumbnail img {
  width: 100%;
  border-radius: 16px;
  margin-bottom: 24px;
  object-fit: cover;
  height: 300px;
}
h1 {
  font-size: 36px;
  margin-bottom: 12px;
  margin-top: 12px;
}
.summary {
  font-size: 16px;
  font-weight: 500;
  color: #333;
  margin-bottom: 8px;
}
.desc {
  color: #888;
  margin-bottom: 20px;
}
.tags {
  margin-bottom: 30px;
}
.tags span {
  display: inline-block;
  margin-right: 8px;
  margin-bottom: 8px;
  background: #f2f2f2;
  padding: 6px 10px;
  border-radius: 8px;
  font-size: 13px;
}
.info-box {
  background: #fff;
  border: 1px solid #e5e5e5;
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 20px;
}
.info-box h2 {
  font-size: 20px;
  margin-bottom: 12px;
}
.highlight {
  border: 1px solid #333;
  background: #fafafa;
}
</style>
