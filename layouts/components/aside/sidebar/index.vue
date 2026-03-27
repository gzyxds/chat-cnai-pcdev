<template>
  <div
    :class="[
      'layout-sidebar',
      settingStore.sideTheme,
      { 'is-collapsed': isCollapsed },
    ]"
    :style="[
      styleVars,
      { width: isCollapsed ? '64px' : 'var(--sidebar-width)' },
    ]"
  >
    <div class="sidebar-inner">
      <!-- 品牌区域 -->
      <TitleLogo />

      <!-- 滚动内容区 -->
      <ElScrollbar class="sidebar-scroll">
        <div class="sidebar-content">
          <!-- 主导航 -->
          <Nav />
          <!-- 功能菜单 -->
          <Menu />
          <!-- 会员订阅 -->
          <MemberSubscribe />
        </div>
      </ElScrollbar>

      <!-- 底部操作区 -->
      <div class="sidebar-footer">
        <ChangeTheme />
        <!-- 折叠切换 -->
        <div class="collapse-btn" @click="toggleCollapse">
          <Icon
            :name="isCollapsed ? 'el-icon-Expand' : 'el-icon-Fold'"
            :size="16"
            class="collapse-icon"
          />
          <span v-if="!isCollapsed" class="collapse-label">收起</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import TitleLogo from "./title-logo.vue";
import Nav from "./nav.vue";
import Menu from "./menu.vue";
import ChangeTheme from "./change-theme.vue";
import MemberSubscribe from "./member-subscribe.vue";
import { useSettingStore } from "@/stores/setting";
import { useLocalStorage } from "@vueuse/core";

const settingStore = useSettingStore();

// ── 折叠状态（持久化到 localStorage）────────────────────────────
const isCollapsed = useLocalStorage("sidebar-collapsed", false);
provide("sidebarCollapsed", isCollapsed);

const toggleCollapse = () => {
  isCollapsed.value = !isCollapsed.value;
};

// ── 主题 CSS 变量 ────────────────────────────────────────────────
const styleVars = computed(() => {
  if (settingStore.sideTheme === "light") {
    return {
      "--aside-bg-color": "var(--el-bg-color)",
      "--aside-color": "var(--el-text-color-primary)",
      "--aside-border-color": "var(--el-border-color-lighter)",
      "--item-hover-bg": "var(--el-fill-color-light)",
      "--item-active-bg": "var(--el-color-primary-light-9)",
      "--item-active-color": "var(--el-color-primary)",
      "--section-title-color": "var(--el-text-color-secondary)",
      "--divider-color": "var(--el-border-color-lighter)",
      "--btn-text": "#ffffff",
      "--btn-text-secondary": "rgba(255, 255, 255, 0.85)",
      "--btn-bg": "rgba(255, 255, 255, 0.2)",
      "--btn-bg-hover": "rgba(255, 255, 255, 0.3)",
      "--btn-border": "rgba(255, 255, 255, 0.3)",
    };
  } else {
    return {
      "--aside-bg-color": "#1a1c1e",
      "--aside-color": "#e5e7eb",
      "--aside-border-color": "#2d2f31",
      "--item-hover-bg": "#2d2f31",
      "--item-active-bg": "rgba(24, 191, 208, 0.2)",
      "--item-active-color": "var(--el-color-primary)",
      "--section-title-color": "#9ca3af",
      "--divider-color": "#2d2f31",
      "--btn-text": "#ffffff",
      "--btn-text-secondary": "rgba(255, 255, 255, 0.75)",
      "--btn-bg": "rgba(255, 255, 255, 0.15)",
      "--btn-bg-hover": "rgba(255, 255, 255, 0.25)",
      "--btn-border": "rgba(255, 255, 255, 0.2)",
    };
  }
});
</script>

<style lang="scss" scoped>
.layout-sidebar {
  height: 100%;
  background-color: var(--aside-bg-color);
  color: var(--aside-color);
  border-right: 1px solid var(--aside-border-color);
  transition: width 0.25s cubic-bezier(0.4, 0, 0.2, 1);
  overflow: hidden;
  flex-shrink: 0;

  :deep(.el-scrollbar__view) {
    height: 100%;
  }
}

.sidebar-inner {
  display: flex;
  flex-direction: column;
  height: 100%;
  // 跟随外层容器宽度，折叠时收缩到 64px
  // 子组件通过 isCollapsed inject 自行居中图标
  width: 100%;
}

.sidebar-scroll {
  flex: 1;
  overflow: hidden;
}

.sidebar-content {
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 12px;
}

.sidebar-footer {
  padding: 8px 12px;
  border-top: 1px solid var(--divider-color);
  transition: padding 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}

// ── 折叠切换按钮 ─────────────────────────────────────────────────
.collapse-btn {
  display: flex;
  align-items: center;
  height: 36px;
  padding: 0 12px;
  border-radius: 8px;
  color: var(--aside-color);
  cursor: pointer;
  transition: background-color 0.2s ease, color 0.2s ease;
  margin-top: 4px;

  &:hover {
    background-color: var(--item-hover-bg);
    color: var(--item-active-color);
  }

  .collapse-icon {
    flex-shrink: 0;
    color: currentColor;
  }

  .collapse-label {
    margin-left: 10px;
    font-size: 13px;
    font-weight: 500;
    white-space: nowrap;
  }
}

// ── 折叠状态全局覆盖 ─────────────────────────────────────────────
.layout-sidebar.is-collapsed {
  // sidebar-content 减少横向 padding，让 52px 内容区充分展示图标
  .sidebar-content {
    padding: 12px 6px;
  }

  // footer 同步减少横向 padding
  .sidebar-footer {
    padding: 8px 6px;
  }

  // 折叠按钮：图标居中，隐藏文字
  .collapse-btn {
    justify-content: center;
    padding: 0;
  }
}
</style>
