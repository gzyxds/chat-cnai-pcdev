<template>
  <div class="app-page">
    <NuxtLayout name="app">
      <div class="h-full flex flex-col app-inner">
        <!-- ═══════════════════════════════════════
                     BANNER
                     ═══════════════════════════════════════ -->
        <div
          class="app-banner"
          :style="{
            backgroundImage: `url(${getImageUrl(
              pageData[0]?.prop?.banner_bg
            )})`,
          }"
        >
          <div class="banner-overlay" />
          <div class="banner-body">
            <h1
              class="banner-title"
              :class="getTitleColor(pageData[0]?.prop?.title_color)"
            >
              {{ pageData[0]?.prop?.title || "AI 应用广场" }}
            </h1>
            <p v-if="!isLoading && showList.length" class="banner-subtitle">
              精选
              <span class="count-num">{{ showList.length }}</span>
              款 AI 工具应用
            </p>
          </div>
        </div>

        <!-- ═══════════════════════════════════════
                     MAIN CONTENT
                     ═══════════════════════════════════════ -->
        <div class="flex-1 min-h-0">
          <ElScrollbar>
            <!-- ─── Skeleton Loading ─── -->
            <template v-if="isLoading">
              <div class="cards-wrap">
                <div class="cards-grid">
                  <div v-for="i in 8" :key="i" class="skeleton-card">
                    <div class="skel-cover" />
                    <div class="skel-body">
                      <div class="skel-line skel-title" />
                      <div class="skel-line skel-desc" />
                      <div class="skel-line skel-desc-short" />
                    </div>
                    <div class="skel-footer">
                      <div class="skel-line skel-cta" />
                    </div>
                  </div>
                </div>
              </div>
            </template>

            <!-- ─── App Cards ─── -->
            <template v-else-if="showList.length">
              <div class="cards-wrap">
                <div class="cards-grid">
                  <NuxtLink
                    v-for="item in showList"
                    :key="item.pcLink.path"
                    :to="getLink(item.pcLink)"
                    class="card-link"
                    :target="
                      typeof getLink(item.pcLink) === 'string'
                        ? '_blank'
                        : '_self'
                    "
                  >
                    <div class="app-card">
                      <!-- Cover Image -->
                      <div class="card-cover">
                        <ElImage
                          :src="getImageUrl(item.image)"
                          fit="cover"
                          class="cover-img"
                        />
                      </div>

                      <!-- Body -->
                      <div class="card-body">
                        <p class="card-title">
                          {{ item.title }}
                        </p>
                        <p v-if="item.desc" class="card-desc">
                          {{ item.desc }}
                        </p>
                      </div>

                      <!-- Footer -->
                      <div class="card-footer">
                        <span class="card-cta">
                          立即使用
                          <Icon name="el-icon-Right" :size="12" />
                        </span>
                      </div>
                    </div>
                  </NuxtLink>
                </div>
              </div>
            </template>

            <!-- ─── Empty State ─── -->
            <template v-else>
              <div class="empty-wrap">
                <emptyCom />
              </div>
            </template>
          </ElScrollbar>
        </div>
      </div>
    </NuxtLayout>
  </div>
</template>

<script setup lang="ts">
import { getdecorate } from "~/api";
import { useAppStore } from "~~/stores/app";
import emptyCom from "@/components/empty-com/index.vue";

const { getImageUrl } = useAppStore();

definePageMeta({
  layout: false,
});

// ─── Reactive state ──────────────────────────────────────────
const decorate = ref<any[]>([]);
const isLoading = ref(true);

// ─── Banner (SSR) ────────────────────────────────────────────
const { data: pages } = await useAsyncData(() => getdecorate({ id: 14 }));

const pageData = computed(() => {
  try {
    return JSON.parse(pages.value.data);
  } catch (error) {
    console.error(error);
    return [];
  }
});

const getTitleColor = computed(() => {
  return (type: number) => {
    switch (type) {
      case 1:
        return "text-black";
      case 2:
        return "text-white";
      case 3:
        return "text-primary";
    }
  };
});

// ─── App list (client) ───────────────────────────────────────
const getData = async () => {
  try {
    const data = await getdecorate({ id: 7 });
    decorate.value = JSON.parse(data.data);
  } catch (e) {
    console.error(e);
  } finally {
    isLoading.value = false;
  }
};

const showList = computed(() => {
  return (
    decorate.value[0]?.content.data.filter((item: any) => item.is_show == 1) ||
    []
  );
});

const getLink = (item: any) => {
  if (item?.type == "custom") {
    return item?.query?.url;
  } else {
    return {
      path: item?.path,
      query: item?.query,
    };
  }
};

getData();
</script>

<style lang="scss" scoped>
// ─────────────────────────────────────────────────────────────────
// OUTER WRAPPER
// ─────────────────────────────────────────────────────────────────
.app-inner {
  background: var(--bg-color-base);
  border-radius: 16px;
  overflow: hidden;
}

// ─────────────────────────────────────────────────────────────────
// BANNER
// ─────────────────────────────────────────────────────────────────
.app-banner {
  flex-shrink: 0;
  height: 144px;
  border-radius: 15px;
  background-color: var(--el-color-primary-light-9);
  background-size: cover;
  background-position: center;
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;

  .banner-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      to bottom,
      rgba(255, 255, 255, 0) 0%,
      rgba(248, 248, 251, 0.5) 100%
    );
    pointer-events: none;
  }

  .banner-body {
    position: relative;
    z-index: 1;
    text-align: center;
  }

  .banner-title {
    font-size: 28px;
    font-weight: 600;
    margin: 0;
    line-height: 1.25;
  }

  .banner-subtitle {
    margin: 7px 0 0;
    font-size: 13px;
    color: var(--el-text-color-secondary);

    .count-num {
      font-weight: 600;
      color: var(--el-color-primary);
    }
  }
}

// ─────────────────────────────────────────────────────────────────
// GRID CONTAINER
// ─────────────────────────────────────────────────────────────────
.cards-wrap {
  padding: 20px;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 16px;
}

.card-link {
  display: block;
  height: 100%;
  text-decoration: none;
}

// ─────────────────────────────────────────────────────────────────
// APP CARD
// ─────────────────────────────────────────────────────────────────
.app-card {
  height: 100%;
  background: #fff;
  border-radius: 14px;
  border: 1px solid var(--el-border-color-extra-light);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  cursor: pointer;
  transition: border-color 0.22s ease, box-shadow 0.22s ease,
    transform 0.22s ease;

  &:hover {
    border-color: var(--el-color-primary-light-5);
    box-shadow: 0 10px 28px rgba(24, 191, 208, 0.13);
    transform: translateY(-3px);

    .cover-img {
      transform: scale(1.05);
    }

    .card-cta {
      color: var(--el-color-primary);
    }
  }
}

// ── Cover image ──────────────────────────────────────────────
.card-cover {
  height: 185px;
  overflow: hidden;
  flex-shrink: 0;

  .cover-img {
    width: 100%;
    height: 100%;
    display: block;
    transition: transform 0.38s ease;
  }
}

// ── Body ─────────────────────────────────────────────────────
.card-body {
  padding: 14px 16px 10px;
  flex: 1;

  .card-title {
    font-size: 15px;
    font-weight: 600;
    color: var(--el-text-color-primary);
    margin: 0;
    line-height: 1.4;
    overflow: hidden;
    display: -webkit-box;
    -webkit-line-clamp: 1;
    -webkit-box-orient: vertical;
  }

  .card-desc {
    font-size: 12px;
    color: var(--el-text-color-secondary);
    margin: 6px 0 0;
    line-height: 1.65;
    overflow: hidden;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }
}

// ── Footer ────────────────────────────────────────────────────
.card-footer {
  padding: 10px 16px 14px;
  border-top: 1px solid var(--el-border-color-extra-light);
  display: flex;
  justify-content: flex-end;

  .card-cta {
    display: inline-flex;
    align-items: center;
    gap: 3px;
    font-size: 12px;
    font-weight: 500;
    color: var(--el-text-color-secondary);
    transition: color 0.15s ease;
  }
}

// ─────────────────────────────────────────────────────────────────
// SKELETON LOADING
// ─────────────────────────────────────────────────────────────────
@keyframes shimmer {
  0% {
    background-position: -200% 0;
  }
  100% {
    background-position: 200% 0;
  }
}

%shimmer-base {
  background: linear-gradient(90deg, #f0f2f5 25%, #e8ebef 50%, #f0f2f5 75%);
  background-size: 200% 100%;
  animation: shimmer 1.6s ease-in-out infinite;
}

.skeleton-card {
  background: #fff;
  border-radius: 14px;
  border: 1px solid var(--el-border-color-extra-light);
  overflow: hidden;

  .skel-cover {
    height: 185px;
    @extend %shimmer-base;
  }

  .skel-body {
    padding: 14px 16px 12px;
  }

  .skel-line {
    border-radius: 5px;
    @extend %shimmer-base;

    &.skel-title {
      height: 16px;
      width: 52%;
    }

    &.skel-desc {
      height: 12px;
      width: 100%;
      margin-top: 10px;
    }

    &.skel-desc-short {
      height: 12px;
      width: 70%;
      margin-top: 6px;
    }

    &.skel-cta {
      height: 12px;
      width: 56px;
    }
  }

  .skel-footer {
    padding: 10px 16px 14px;
    border-top: 1px solid var(--el-border-color-extra-light);
    display: flex;
    justify-content: flex-end;
  }
}

// ─────────────────────────────────────────────────────────────────
// EMPTY STATE
// ─────────────────────────────────────────────────────────────────
.empty-wrap {
  min-height: 420px;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>
