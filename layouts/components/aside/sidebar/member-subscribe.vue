<template>
  <el-tooltip content="开通会员" placement="right" :disabled="!isCollapsed">
    <NuxtLink
      v-if="showMember"
      class="member-card"
      :class="{ 'member-card--collapsed': isCollapsed }"
      :to="memberLink"
    >
      <!-- 展开态：两行纵向布局 -->
      <template v-if="!isCollapsed">
        <!-- 第一行：皇冠图标 + 标题 -->
        <div class="card-top">
          <div class="card-icon">
            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <path d="M3 20h18" />
              <path d="M3 20V9l4.5 5L12 4l4.5 10L21 9v11" />
            </svg>
          </div>
          <span class="card-title">会员专享</span>
        </div>
        <!-- 第二行：描述 + 开通按钮 -->
        <div class="card-bottom">
          <span class="card-desc">解锁更多高级功能</span>
          <span class="card-btn">开通</span>
        </div>
      </template>

      <!-- 折叠态：44×44 正方形微圆角，皇冠居中 -->
      <template v-else>
        <svg
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          class="crown-icon"
        >
          <path d="M3 20h18" />
          <path d="M3 20V9l4.5 5L12 4l4.5 10L21 9v11" />
        </svg>
      </template>
    </NuxtLink>
  </el-tooltip>
</template>

<script setup lang="ts">
const isCollapsed = inject<Ref<boolean>>("sidebarCollapsed", ref(false));

const showMember = computed(() => true);
const memberLink = computed(() => "/openvip");
</script>

<style lang="scss" scoped>
// ── 展开态：渐变卡片（全宽，两行布局）──────────────────────────────
.member-card {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 6px;
  padding: 12px 14px;
  margin: 12px 0 8px;
  background: linear-gradient(
    135deg,
    var(--gradient-1) 0%,
    var(--gradient-2) 100%
  );
  border-radius: 14px;
  text-decoration: none;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;

  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(24, 191, 208, 0.3);
  }

  // ── 折叠态：与 nav-item--collapsed 完全对齐 ─────────────────────
  // 不设 width / align-self → 父级 stretch 自然撑满（与 nav-item 一致）
  &--collapsed {
    flex-direction: row;
    align-items: center;
    justify-content: center;
    height: 44px; // 与 nav-item 相同
    padding: 0;
    gap: 0;
    margin: 4px 0;
    border-radius: 10px; // 与 nav-item 相同

    &:hover {
      transform: translateY(-1px);
      box-shadow: 0 4px 14px rgba(24, 191, 208, 0.35);
    }
  }
}

// ── 展开态第一行：图标 + 标题 ─────────────────────────────────────
.card-top {
  display: flex;
  align-items: center;
  gap: 7px;
}

.card-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 18px;
  height: 18px;

  svg {
    width: 17px;
    height: 17px;
    stroke: rgba(255, 255, 255, 0.95);
  }
}

.card-title {
  font-size: 13px;
  font-weight: 600;
  color: #fff;
  white-space: nowrap;
  line-height: 1;
}

// ── 展开态第二行：描述 + 按钮 ──────────────────────────────────────
.card-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
}

.card-desc {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.8);
  flex: 1;
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  line-height: 1;
}

.card-btn {
  flex-shrink: 0;
  padding: 3px 9px;
  background-color: rgba(255, 255, 255, 0.22);
  color: #fff;
  font-size: 11px;
  font-weight: 500;
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.35);
  white-space: nowrap;
  line-height: 1.4;
  transition: background-color 0.2s ease;

  &:hover {
    background-color: rgba(255, 255, 255, 0.32);
  }
}

// ── 折叠态：皇冠图标（直接作为 flex 子元素，父级负责居中）────────────
.crown-icon {
  width: 20px;
  height: 20px;
  stroke: #fff;
  flex-shrink: 0;
}
</style>
