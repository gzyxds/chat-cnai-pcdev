<template>
    <div class="h-full flex pb-[12px]" :class="{ 'no-main-left': !hasMainLeft }">
        <slot name="mainLeft" />
        <div class="flex-1 min-w-0 h-full px-[12px] " :class="{ 'full-width': !hasMainLeft }">
            <slot />
        </div>
        <slot name="mainRight" />
    </div>
</template>
<script setup lang="ts">
import { useSlots, computed } from 'vue'

const slots = useSlots()
const hasMainLeft = computed(() => !!slots.mainLeft)
</script>

<style lang="scss" scoped>
.no-main-left {
    padding-left: 0;
}

.full-width {
    padding-left: 0 !important;
    margin-left: 0 !important;
}
</style>