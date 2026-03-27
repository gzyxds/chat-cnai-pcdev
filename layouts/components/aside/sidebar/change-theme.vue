<template>
  <el-tooltip
    :content="settingStore.sideTheme === 'light' ? '深色模式' : '浅色模式'"
    placement="right"
    :disabled="!isCollapsed"
  >
    <div
      class="theme-toggle"
      :class="{ 'theme-toggle--collapsed': isCollapsed }"
      @click="changeTheme"
    >
      <!-- 模式图标（始终显示） -->
      <div class="toggle-icon">
        <Icon
          v-if="settingStore.sideTheme === 'light'"
          name="el-icon-Moon"
          :size="18"
        />
        <Icon v-else name="el-icon-Sunny" :size="18" />
      </div>

      <!-- 文字：折叠时 v-if 移除 -->
      <span v-if="!isCollapsed" class="toggle-text">
        {{ settingStore.sideTheme === "light" ? "深色模式" : "浅色模式" }}
      </span>
    </div>
  </el-tooltip>
</template>

<script lang="ts" setup>
import { useSettingStore } from "@/stores/setting";

const settingStore = useSettingStore();
const isCollapsed = inject<Ref<boolean>>("sidebarCollapsed", ref(false));

const changeTheme = () => {
  if (settingStore.sideTheme === "light") {
    settingStore.setSetting({ key: "sideTheme", value: "dark" });
  } else {
    settingStore.setSetting({ key: "sideTheme", value: "light" });
  }
};
</script>

<style lang="scss" scoped>
.theme-toggle {
  display: flex;
  align-items: center;
  height: 36px;
  padding: 0 12px;
  border-radius: 8px;
  color: var(--aside-color);
  cursor: pointer;
  gap: 10px;
  transition: background-color 0.2s ease, color 0.2s ease, padding 0.25s ease;

  &:hover {
    background-color: var(--item-hover-bg);
    color: var(--item-active-color);
  }

  // 折叠时居中图标
  &--collapsed {
    justify-content: center;
    padding: 0;
    gap: 0;
  }
}

.toggle-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  flex-shrink: 0;

  :deep(.el-icon) {
    font-size: 18px;
    width: 18px;
    height: 18px;
  }
}

.toggle-text {
  font-size: 14px;
  font-weight: 500;
  white-space: nowrap;
  flex: 1;
}
</style>
