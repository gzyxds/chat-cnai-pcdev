<template>
  <div class="nav-section">
    <!-- 分组标题：折叠时用 v-if 完全移除 -->
    <div v-if="!isCollapsed" class="nav-section-title">导航</div>

    <div class="nav-list">
      <template v-for="(item, index) in nav" :key="index">
        <el-tooltip
          v-if="!item?.hidden"
          :content="item.name"
          placement="right"
          :disabled="!isCollapsed"
        >
          <NuxtLink
            :to="getLink(item)"
            class="nav-item"
            :class="{
              active: currentIndex === index,
              'nav-item--collapsed': isCollapsed,
            }"
            :target="typeof getLink(item) == 'string' ? '_blank' : '_self'"
            @click="currentIndex = index"
          >
            <div class="nav-item-icon">
              <img
                class="icon-img"
                :src="currentIndex === index ? item.selected : item.unselected"
              />
            </div>
            <!-- 文字：折叠时用 v-if 完全移除 -->
            <span v-if="!isCollapsed" class="nav-item-text">
              {{ item.name }}
            </span>
            <span v-if="item.badge && !isCollapsed" class="nav-item-badge">
              {{ item.badge }}
            </span>
          </NuxtLink>
        </el-tooltip>
      </template>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useAppStore } from "~/stores/app";

const route = useRoute();
const currentIndex = ref(-1);
const appStore = useAppStore();
const isCollapsed = inject<Ref<boolean>>("sidebarCollapsed", ref(false));

const nav = computed(() => {
  return (
    appStore.getTabbarConfig.nav
      ?.filter((item: any) => item.is_show == "1")
      .map((item: any) => {
        return {
          ...item,
          selected: appStore.getImageUrl(item.selected),
          unselected: appStore.getImageUrl(item.unselected),
        };
      }) || []
  );
});

const routeIndex = nav.value.findIndex((nav) => {
  const routePath =
    route.path === "/" ? route.path : route.path.replace(/\/$/, "");
  return (
    nav.link?.path === route.meta.activePath || nav.link?.path === routePath
  );
});

if (routeIndex !== -1) {
  currentIndex.value = routeIndex;
}

const getLink = (item: any) => {
  if (item.link?.type == "custom") {
    return item.link?.query?.url;
  }
  return {
    path: item.link?.path,
    query: item.link?.query,
  };
};
</script>

<style lang="scss" scoped>
.nav-section {
  margin-bottom: 8px;
}

// ── 分组标题（仅展开时渲染）──────────────────────────────────────
.nav-section-title {
  font-size: 11px;
  font-weight: 600;
  color: var(--section-title-color);
  padding: 6px 12px;
  margin-bottom: 4px;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  white-space: nowrap;
}

.nav-list {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

// ── 导航项 ───────────────────────────────────────────────────────
.nav-item {
  display: flex;
  align-items: center;
  height: 44px;
  padding: 0 12px;
  border-radius: 10px;
  color: var(--aside-color);
  text-decoration: none;
  transition: background-color 0.2s ease, color 0.2s ease, padding 0.25s ease,
    box-shadow 0.2s ease;
  cursor: pointer;
  position: relative;

  &:hover {
    background-color: var(--item-hover-bg);
  }

  // ── 激活态 ──
  &.active {
    background-color: var(--item-active-bg);
    color: var(--item-active-color);
    font-weight: 500;

    // 展开激活：左侧竖条
    &::before {
      content: "";
      position: absolute;
      left: 0;
      top: 50%;
      transform: translateY(-50%);
      width: 3px;
      height: 20px;
      background-color: var(--item-active-color);
      border-radius: 0 2px 2px 0;
    }

    .nav-item-icon .icon-img {
      filter: brightness(1.2);
    }

    // 折叠激活：inset box-shadow（不受 overflow 影响）+ 图标增强
    &.nav-item--collapsed {
      box-shadow: inset 3px 0 0 var(--item-active-color);

      &::before {
        display: none;
      }

      .nav-item-icon {
        transform: scale(1.15);
        filter: drop-shadow(0 0 4px var(--item-active-color));
      }
    }
  }

  // ── 折叠态：图标居中 ──
  &--collapsed {
    justify-content: center;
    padding: 0 !important;

    &:hover .nav-item-icon {
      transform: scale(1.1);
    }
  }
}

.nav-item-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  flex-shrink: 0;
  transition: transform 0.2s ease, filter 0.2s ease;
}

.icon-img {
  width: 18px;
  height: 18px;
  object-fit: contain;
}

// ── 导航文字（仅展开时渲染，无需折叠动画）──────────────────────
.nav-item-text {
  margin-left: 12px;
  font-size: 14px;
  line-height: 1.5;
  flex: 1;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.nav-item-badge {
  font-size: 11px;
  padding: 2px 6px;
  background-color: var(--el-color-danger);
  color: #fff;
  border-radius: 6px;
  font-weight: 500;
  flex-shrink: 0;
}
</style>
