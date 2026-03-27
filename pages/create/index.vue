<template>
  <NuxtLayout name="default">
    <div class="h-full flex creation-page">
      <!-- ═══════════════════════════════════════════
                 LEFT SIDEBAR — Category Navigation
                 ═══════════════════════════════════════════ -->
      <aside class="creation-sidebar">
        <!-- Brand Area -->
        <div class="sidebar-brand">
          <div class="brand-icon-wrap">
            <Icon name="el-icon-EditPen" :size="18" color="#fff" />
          </div>
          <div class="brand-text">
            <div class="brand-title">AI 创作广场</div>
            <div class="brand-sub">精选创作模型</div>
          </div>
        </div>

        <!-- Category List -->
        <div class="sidebar-nav">
          <p class="nav-section-label">全部分类</p>
          <template v-for="(item, index) in categoryList" :key="index">
            <div
              v-if="Object.keys(item).includes('name')"
              class="nav-item"
              :class="{
                'nav-item--active': item.id === queryParams.category_id,
              }"
              @click="selectCategory(index)"
            >
              <Icon name="el-icon-Document" :size="15" class="nav-icon" />
              <span class="nav-name line-clamp-1">{{ item.name }}</span>
            </div>
          </template>
        </div>
      </aside>

      <!-- ═══════════════════════════════════════════
                 RIGHT CONTENT — Banner + Search + Cards
                 ═══════════════════════════════════════════ -->
      <div class="content-wrap">
        <!-- Compact Banner Header -->
        <div
          class="content-banner"
          :style="{
            backgroundImage: `url(${getImageUrl(
              pageData[0]?.prop?.banner_bg
            )})`,
          }"
        >
          <div class="banner-overlay" />
          <div class="banner-inner">
            <div class="banner-left">
              <h1
                class="banner-title"
                :class="getTitleColor(pageData[0]?.prop?.title_color)"
              >
                {{ pageData[0]?.prop?.title || "AI 创作广场" }}
              </h1>
              <p class="banner-sub">
                精选
                <span class="banner-count">{{ state.count }}</span>
                款 AI 创作模型，助力内容创作
              </p>
            </div>
            <div class="banner-search-wrap">
              <el-input
                v-model="queryParams.keyword"
                placeholder="搜索创作模型..."
                :prefix-icon="Search"
                clearable
                class="banner-search"
              />
            </div>
          </div>
        </div>

        <!-- Toolbar: active filter + count -->
        <div class="content-toolbar">
          <div class="toolbar-left">
            <transition name="tag-slide">
              <span v-if="currentCategoryName" class="active-tag">
                {{ currentCategoryName }}
                <Icon
                  name="el-icon-Close"
                  :size="10"
                  class="ml-[4px] cursor-pointer"
                  @click.stop="clearCategory"
                />
              </span>
            </transition>
            <span class="toolbar-count"> {{ state.lists.length }} 个模型 </span>
          </div>
        </div>

        <!-- Model Cards -->
        <main class="content-main">
          <div
            v-if="state.lists.length"
            v-infinite-scroll="handleLoadMoreLists"
            :infinite-scroll-delay="200"
            :infinite-scroll-distance="100"
            :infinite-scroll-disabled="canLoadMore"
            class="cards-scroll-body"
          >
            <div class="cards-grid">
              <NuxtLink
                v-for="(item, index) in state.lists"
                :key="index"
                :to="`/create/produce?id=${item?.id}`"
                class="card-link"
              >
                <div class="model-card">
                  <!-- Card Top -->
                  <div class="card-top">
                    <img class="card-icon" :src="item?.image" alt="" />
                    <div class="card-meta">
                      <div class="card-name">
                        {{ item?.name }}
                      </div>
                      <div v-if="item?.tips" class="card-desc">
                        {{ item?.tips }}
                      </div>
                    </div>
                    <div
                      class="card-star"
                      :class="{ 'is-starred': item?.is_collect }"
                      @click.prevent="Collection(item)"
                    >
                      <Icon
                        v-if="item?.is_collect == false"
                        :size="16"
                        color="#d0d0d0"
                        name="el-icon-Star"
                      />
                      <Icon
                        v-if="item?.is_collect == true"
                        :size="16"
                        name="el-icon-StarFilled"
                        color="#FFB529"
                      />
                    </div>
                  </div>

                  <!-- Card Bottom -->
                  <div class="card-bottom">
                    <span class="card-heat">
                      🔥 {{ item.use_num }} 人使用
                    </span>
                    <span class="card-cta">
                      开始创作
                      <Icon name="el-icon-Right" :size="11" />
                    </span>
                  </div>
                </div>
              </NuxtLink>
            </div>

            <!-- Loading / End States -->
            <div class="list-status">
              <div v-if="state.loading" class="flex items-center gap-2">
                <el-icon class="is-loading" :size="15">
                  <Loading />
                </el-icon>
                <span>加载中...</span>
              </div>
              <span v-if="canLoadMore && !state.loading">
                — 已加载全部模型 —
              </span>
            </div>
          </div>

          <div v-else class="h-full flex items-center justify-center">
            <emptyCom />
          </div>
        </main>
      </div>
    </div>
  </NuxtLayout>
</template>

<script setup lang="ts">
import { watchDebounced } from "@vueuse/core";
import {
  getCreationCategory,
  creationCollection,
  getCreationListsByCategory,
} from "@/api/create";
import emptyCom from "@/components/empty-com/index.vue";
import { Loading, Search } from "@element-plus/icons-vue";
import { getdecorate } from "~/api";
import { useAppStore } from "~/stores/app";

const { getImageUrl } = useAppStore();

const queryParams = reactive({
  category_id: 0,
  keyword: "",
});

const { data: pages } = await useAsyncData(() => getdecorate({ id: 12 }));
const { data: creationLists, refresh: getLists } = await useAsyncData(() =>
  getCreationListsByCategory(queryParams)
);
const { data: categoryList } = await useAsyncData(() => getCreationCategory(), {
  default() {
    return [];
  },
});

const state = reactive({
  page: 1,
  size: 25,
  count: creationLists.value.count,
  loading: false,
  lists: creationLists.value.lists,
});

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

// Current active category name for toolbar tag
const currentCategoryName = computed(() => {
  if (!queryParams.category_id) return "";
  const found = (categoryList.value as any[])?.find(
    (item: any) => item.id === queryParams.category_id
  );
  return (found as any)?.name || "";
});

// Whether all pages are loaded
const canLoadMore = computed(() => {
  return state.page * state.size > state?.lists?.length;
});

const resetPages = async () => {
  state.page = 1;
  await getLists();
  state.lists = [];
  state.count = creationLists.value.count;
  await nextTick();
  state.lists = creationLists.value.lists;
};

const handleQueryLists = async () => {
  const data = await getCreationListsByCategory({
    ...queryParams,
    page_no: state.page,
    page_size: state.size,
  });
  state.page = data.page_no;
  state.count = data.count;
  if (data.page_no === 1) {
    state.lists = data.lists;
  } else {
    state.lists.push(...data.lists);
  }
  setTimeout(() => (state.loading = false), 500);
};

const handleLoadMoreLists = async () => {
  if (state.loading) return;
  if (canLoadMore.value) return;
  state.page += 1;
  try {
    state.loading = true;
    await handleQueryLists();
  } catch (e) {
    state.loading = false;
  }
};

const selectCategory = async (index: any) => {
  queryParams.category_id = (categoryList.value as any[])[index]?.id;
  await resetPages();
};

const clearCategory = async () => {
  queryParams.category_id = 0;
  await resetPages();
};

const Collection = async (row: any) => {
  try {
    await creationCollection({ id: row.id });
    row.is_collect = !row.is_collect;
  } catch (e) {}
};

definePageMeta({
  layout: false,
});

watchDebounced(
  () => queryParams.keyword,
  () => {
    state.page = 1;
    resetPages();
  },
  {
    debounce: 500,
  }
);
</script>

<style lang="scss" scoped>
// ─────────────────────────────────────────────────────────────────
// OUTER WRAPPER
// ─────────────────────────────────────────────────────────────────
.creation-page {
  background: var(--bg-color-base);
  border-radius: 16px;
  overflow: hidden;
}

// ─────────────────────────────────────────────────────────────────
// LEFT SIDEBAR
// ─────────────────────────────────────────────────────────────────
.creation-sidebar {
  width: 182px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  background: #fff;
  border-right: 1px solid var(--el-border-color-extra-light);
  overflow: hidden;
}

// Brand header
.sidebar-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 20px 16px 18px;
  background: linear-gradient(
    140deg,
    var(--el-color-primary-light-9) 0%,
    #fff 70%
  );
  border-bottom: 1px solid var(--el-border-color-extra-light);
  flex-shrink: 0;

  .brand-icon-wrap {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(
      135deg,
      var(--gradient-1) 0%,
      var(--gradient-2) 100%
    );
  }

  .brand-title {
    font-size: 14px;
    font-weight: 600;
    color: var(--el-text-color-primary);
    line-height: 1.3;
  }

  .brand-sub {
    font-size: 11px;
    color: var(--el-text-color-placeholder);
    margin-top: 2px;
  }
}

// Category scroll area
.sidebar-nav {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding: 12px 8px 20px;

  &::-webkit-scrollbar {
    width: 3px;
  }
  &::-webkit-scrollbar-thumb {
    border-radius: 2px;
    background: rgba(144, 147, 153, 0.2);
  }
}

.nav-section-label {
  font-size: 11px;
  font-weight: 500;
  color: var(--el-text-color-placeholder);
  letter-spacing: 0.06em;
  text-transform: uppercase;
  padding: 2px 10px 10px;
  margin: 0;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 10px 12px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  color: var(--el-text-color-regular);
  transition: background 0.15s ease, color 0.15s ease;
  margin-bottom: 3px;
  position: relative;

  .nav-icon {
    flex-shrink: 0;
    color: var(--el-text-color-placeholder);
    transition: color 0.15s ease;
  }

  .nav-name {
    flex: 1;
    min-width: 0;
    line-height: 1.4;
    letter-spacing: 0.01em;
  }

  &:hover {
    background: var(--el-fill-color-light);
    color: var(--el-text-color-primary);

    .nav-icon {
      color: var(--el-text-color-regular);
    }
  }

  &--active {
    background: var(--el-color-primary-light-9);
    color: var(--el-color-primary);
    font-weight: 600;

    &::before {
      content: "";
      position: absolute;
      left: 0;
      top: 50%;
      transform: translateY(-50%);
      width: 3px;
      height: 55%;
      border-radius: 0 2px 2px 0;
      background: linear-gradient(180deg, var(--gradient-1), var(--gradient-2));
    }

    .nav-icon {
      color: var(--el-color-primary);
    }
  }
}

// ─────────────────────────────────────────────────────────────────
// RIGHT CONTENT WRAP
// ─────────────────────────────────────────────────────────────────
.content-wrap {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  background: var(--bg-color-base);
}

// ─────────────────────────────────────────────────────────────────
// BANNER HEADER
// ─────────────────────────────────────────────────────────────────
.content-banner {
  flex-shrink: 0;
  height: 148px;
  background-color: var(--el-color-primary-light-9);
  background-size: cover;
  background-position: center;
  position: relative;
  overflow: hidden;

  .banner-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      to bottom,
      rgba(255, 255, 255, 0) 0%,
      rgba(248, 248, 251, 0.55) 100%
    );
    pointer-events: none;
  }

  .banner-inner {
    position: relative;
    z-index: 1;
    height: 100%;
    padding: 0 24px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
  }

  .banner-left {
    flex: 1;
    min-width: 0;
  }

  .banner-title {
    font-size: 22px;
    font-weight: 600;
    line-height: 1.3;
    margin: 0;
  }

  .banner-sub {
    font-size: 12px;
    color: var(--el-text-color-secondary);
    margin: 5px 0 0;

    .banner-count {
      font-weight: 600;
      color: var(--el-color-primary);
    }
  }

  .banner-search-wrap {
    flex-shrink: 0;
    width: 290px;
  }

  .banner-search {
    :deep(.el-input__wrapper) {
      background: rgba(255, 255, 255, 0.9) !important;
      box-shadow: 0 2px 14px rgba(24, 191, 208, 0.1) !important;
      border: 1px solid rgba(255, 255, 255, 0.7) !important;
      border-radius: 10px;
      backdrop-filter: blur(8px);
      height: 40px;
    }

    :deep(.el-input__inner) {
      font-size: 13px;
    }
  }
}

// ─────────────────────────────────────────────────────────────────
// TOOLBAR
// ─────────────────────────────────────────────────────────────────
.content-toolbar {
  flex-shrink: 0;
  padding: 9px 20px;
  background: #fff;
  border-bottom: 1px solid var(--el-border-color-extra-light);
  display: flex;
  align-items: center;
  min-height: 42px;
}

.toolbar-left {
  display: flex;
  align-items: center;
  gap: 10px;
}

.active-tag {
  display: inline-flex;
  align-items: center;
  padding: 3px 10px 3px 12px;
  border-radius: 100px;
  font-size: 12px;
  font-weight: 500;
  background: linear-gradient(
    90deg,
    var(--gradient-1) 0%,
    var(--gradient-2) 100%
  );
  color: #fff;
  line-height: 1.6;
}

.toolbar-count {
  font-size: 12px;
  color: var(--el-text-color-secondary);
}

// ─────────────────────────────────────────────────────────────────
// MAIN SCROLL AREA
// ─────────────────────────────────────────────────────────────────
.content-main {
  flex: 1;
  min-height: 0;
  overflow-y: auto;

  &::-webkit-scrollbar {
    width: 4px;
  }
  &::-webkit-scrollbar-thumb {
    border-radius: 2px;
    background: rgba(144, 147, 153, 0.25);
  }
}

.cards-scroll-body {
  padding: 20px;
}

// ─────────────────────────────────────────────────────────────────
// CARDS GRID
// ─────────────────────────────────────────────────────────────────
.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
  gap: 14px;
}

.card-link {
  display: block;
  height: 100%;
  text-decoration: none;
}

.model-card {
  height: 100%;
  background: #fff;
  border-radius: 12px;
  padding: 16px;
  border: 1px solid var(--el-border-color-extra-light);
  display: flex;
  flex-direction: column;
  cursor: pointer;
  transition: border-color 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease;

  &:hover {
    border-color: var(--el-color-primary-light-5);
    box-shadow: 0 8px 24px rgba(24, 191, 208, 0.11);
    transform: translateY(-2px);

    .card-cta {
      color: var(--el-color-primary);
    }

    .card-star {
      opacity: 1;
    }
  }
}

// Card Top section
.card-top {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  flex: 1;

  .card-icon {
    width: 40px;
    height: 40px;
    border-radius: 10px;
    flex-shrink: 0;
    object-fit: cover;
  }

  .card-meta {
    flex: 1;
    min-width: 0;

    .card-name {
      font-size: 14px;
      font-weight: 600;
      color: var(--el-text-color-primary);
      overflow: hidden;
      display: -webkit-box;
      -webkit-line-clamp: 1;
      -webkit-box-orient: vertical;
      line-height: 1.4;
    }

    .card-desc {
      font-size: 12px;
      color: var(--el-text-color-secondary);
      margin-top: 4px;
      line-height: 1.55;
      overflow: hidden;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
    }
  }

  .card-star {
    flex-shrink: 0;
    opacity: 0;
    transition: opacity 0.15s ease;
    cursor: pointer;
    padding: 2px;

    &.is-starred {
      opacity: 1;
    }
  }
}

// Card Bottom section
.card-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 14px;
  padding-top: 12px;
  border-top: 1px solid var(--el-border-color-extra-light);

  .card-heat {
    font-size: 11px;
    color: var(--el-text-color-placeholder);
  }

  .card-cta {
    display: flex;
    align-items: center;
    gap: 3px;
    font-size: 12px;
    font-weight: 500;
    color: var(--el-text-color-secondary);
    transition: color 0.15s ease;
  }
}

// ─────────────────────────────────────────────────────────────────
// LIST STATUS (loading / end)
// ─────────────────────────────────────────────────────────────────
.list-status {
  padding: 28px 0 8px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: var(--el-text-color-placeholder);
}

// ─────────────────────────────────────────────────────────────────
// TRANSITION
// ─────────────────────────────────────────────────────────────────
.tag-slide-enter-active,
.tag-slide-leave-active {
  transition: all 0.2s ease;
}
.tag-slide-enter-from,
.tag-slide-leave-to {
  opacity: 0;
  transform: translateX(-6px);
}
</style>
