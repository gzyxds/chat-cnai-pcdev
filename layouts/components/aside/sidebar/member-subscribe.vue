<template>
  <el-tooltip content="开通会员" placement="right" :disabled="!isCollapsed">
    <NuxtLink v-if="showMember" class="member-wrap" :to="memberLink">
      <!-- ── 展开态：渐变卡片 ── -->
      <div v-if="!isCollapsed" class="member-card">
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
        <div class="card-bottom">
          <span class="card-desc">解锁更多高级功能</span>
          <span class="card-btn">开通</span>
        </div>
      </div>

      <!-- ── 折叠态：44×44 正方形微圆角渐变按钮 ── -->
      <div v-else class="member-icon-btn">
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
    </NuxtLink>
  </el-tooltip>
</template>

<script setup lang="ts">
const isCollapsed = inject<Ref<boolean>>("sidebarCollapsed", ref(false));
const showMember = computed(() => true);
const memberLink = computed(() => "/openvip");
</script>

<style lang="scss" scoped>
// ── NuxtLink：仅路由，无视觉样式 ───────────────────────────────────
.member-wrap {
  display: block;
  text-decoration: none;
  margin: 12px 0 8px;
}

// ── 展开态：全宽渐变卡片（两行布局）────────────────────────────────
.member-card {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 6px;
  padding: 12px 14px;
  background: linear-gradient(
    135deg,
    var(--gradient-1) 0%,
    var(--gradient-2) 100%
  );
  border-radius: 14px;
  transition: transform 0.2s ease;

  &:hover {
    transform: translateY(-2px);
  }
}

// 第一行：图标 + 标题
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

// 第二行：描述 + 按钮
.card-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
}

.card-desc {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.82);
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
  background-color: rgba(255, 255, 255, 0.2);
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

// ── 折叠态：44×44 正方形微圆角渐变按钮 ─────────────────────────────
// NuxtLink 是块级元素（撑满父容器宽度），
// margin: 0 auto 在块流中可靠地将固定宽度的子元素水平居中。
.member-icon-btn {
  width: 44px;
  height: 44px;
  margin: 0 auto;
  border-radius: 8px;
  box-sizing: border-box;
  background: linear-gradient(
    135deg,
    var(--gradient-1) 0%,
    var(--gradient-2) 100%
  );
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.2s ease;

  &:hover {
    transform: translateY(-2px);
  }

  svg {
    width: 20px;
    height: 20px;
    stroke: #fff;
    flex-shrink: 0;
  }
}
</style>
