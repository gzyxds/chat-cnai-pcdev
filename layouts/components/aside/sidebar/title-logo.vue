<template>
  <NuxtLink
    v-if="appStore.getWebsiteConfig.pc_logo"
    class="brand-logo"
    :class="{ 'brand-logo--collapsed': isCollapsed }"
    to="/"
  >
    <img class="logo-img" :src="appStore.getWebsiteConfig.pc_logo" alt="Logo" />
    <!-- 品牌名：折叠时 v-if 移除 -->
    <span v-if="!isCollapsed" class="logo-text">
      {{ appStore.getWebsiteConfig.pc_title }}
    </span>
  </NuxtLink>
</template>

<script lang="ts" setup>
import { useAppStore } from "~~/stores/app";

const appStore = useAppStore();
const isCollapsed = inject<Ref<boolean>>("sidebarCollapsed", ref(false));
</script>

<style lang="scss" scoped>
.brand-logo {
  display: flex;
  align-items: center;
  height: 60px;
  padding: 0 14px;
  margin-bottom: 8px;
  text-decoration: none;
  border-radius: 12px;
  transition: background-color 0.2s ease, padding 0.25s ease;
  flex-shrink: 0;

  &:hover {
    background-color: var(--item-hover-bg);
  }

  // 折叠时居中 logo
  &--collapsed {
    justify-content: center;
    padding: 0;
  }
}

.logo-img {
  width: 28px;
  height: 28px;
  object-fit: contain;
  flex-shrink: 0;
  border-radius: 6px;
}

// 品牌名（仅展开时渲染）
.logo-text {
  margin-left: 10px;
  font-size: 15px;
  font-weight: 600;
  color: var(--aside-color);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  letter-spacing: 0.3px;
}
</style>
