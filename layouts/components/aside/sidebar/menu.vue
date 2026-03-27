<template>
  <div class="menu-section">
    <!-- 分组标题：折叠时用 v-if 完全移除 -->
    <div v-if="!isCollapsed" class="menu-section-title">功能</div>

    <div class="menu-list">
      <MenuItem
        v-for="(item, index) in menu"
        :key="index"
        :to="{
          path: item.link?.path,
          query: item.link?.query,
        }"
        :selected="item.selected"
        :unselected="item.unselected"
        :name="item.name"
      />
      <Server>
        <MenuItem icon="local-icon-customer_service" name="联系客服" />
      </Server>
    </div>
  </div>
</template>

<script setup lang="ts">
import MenuItem from "./menu-item.vue";
import { useAppStore } from "@/stores/app";
import Server from "./server.vue";

const appStore = useAppStore();
const isCollapsed = inject<Ref<boolean>>("sidebarCollapsed", ref(false));

const menu = computed(() => {
  return (
    appStore.getTabbarConfig.menu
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
</script>

<style lang="scss" scoped>
.menu-section {
  margin-top: auto;
  padding-top: 12px;
  border-top: 1px solid var(--divider-color);
}

// ── 分组标题（仅展开时渲染）──────────────────────────────────────
.menu-section-title {
  font-size: 11px;
  font-weight: 600;
  color: var(--section-title-color);
  padding: 6px 12px;
  margin-bottom: 4px;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  white-space: nowrap;
}

.menu-list {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
</style>
