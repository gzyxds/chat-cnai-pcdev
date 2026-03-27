<template>
  <el-tooltip :content="name" placement="right" :disabled="!isCollapsed">
    <NuxtLink
      :to="getLink"
      :target="typeof getLink == 'string' ? '_blank' : '_self'"
    >
      <div
        class="menu-item"
        :class="{
          'menu-item--active': isActive,
          'menu-item--collapsed': isCollapsed,
        }"
      >
        <div class="menu-item-icon">
          <Icon v-if="icon" :name="icon" :size="18" />
          <img
            v-else
            class="icon-img"
            :src="isActive ? selected : unselected"
          />
        </div>
        <!-- 文字：折叠时用 v-if 完全移除 -->
        <span v-if="!isCollapsed" class="menu-item-text">
          {{ name }}
        </span>
      </div>
    </NuxtLink>
  </el-tooltip>
</template>

<script setup lang="ts">
import { RouteLocationPathRaw } from "vue-router";

const props = defineProps<{
  to?: RouteLocationPathRaw;
  icon?: string;
  selected?: string;
  unselected?: string;
  name: string;
}>();

const route = useRoute();
const isCollapsed = inject<Ref<boolean>>("sidebarCollapsed", ref(false));

const isActive = computed(() => {
  const routePath =
    route.path === "/" ? route.path : route.path.replace(/\/$/, "");
  return (
    props.to &&
    (props.to.path === route.meta.activePath || props.to.path === routePath)
  );
});

const getLink = computed(() => {
  const to: any = props.to as any;
  if (to?.path == "/pages/webview/webview" && to?.path) {
    return to.query.url;
  }
  return to;
});
</script>

<style lang="scss" scoped>
.menu-item {
  display: flex;
  align-items: center;
  height: 44px;
  padding: 0 12px;
  border-radius: 10px;
  color: var(--aside-color);
  transition: background-color 0.2s ease, color 0.2s ease, padding 0.25s ease,
    box-shadow 0.2s ease;
  cursor: pointer;
  position: relative;

  &:hover {
    background-color: var(--item-hover-bg);
  }

  // ── 激活态 ──
  &--active {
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

    .menu-item-icon {
      svg,
      img {
        filter: brightness(1.2);
      }
    }

    // 折叠激活：inset 指示条 + 图标增强
    &.menu-item--collapsed {
      box-shadow: inset 3px 0 0 var(--item-active-color);

      &::before {
        display: none;
      }

      .menu-item-icon {
        transform: scale(1.15);
        filter: drop-shadow(0 0 4px var(--item-active-color));
      }
    }
  }

  // ── 折叠态：图标居中 ──
  &--collapsed {
    justify-content: center;
    padding: 0 !important;

    &:hover .menu-item-icon {
      transform: scale(1.1);
    }
  }
}

.menu-item-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  flex-shrink: 0;
  transition: transform 0.2s ease, filter 0.2s ease;

  :deep(.el-icon) {
    width: 18px;
    height: 18px;
  }
}

.icon-img {
  width: 18px;
  height: 18px;
  object-fit: contain;
}

// ── 菜单文字（仅展开时渲染）──────────────────────────────────────
.menu-item-text {
  margin-left: 12px;
  font-size: 14px;
  line-height: 1.5;
  flex: 1;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
</style>
