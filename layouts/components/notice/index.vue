<template>
    <ElDialog v-model="showNotice" width="600" append-to-body>
        <template #header>
            <div class="text-lg text-center font-medium" v-if="openBulletin">
                {{ bulletinTitle }}
            </div>
        </template>
        <el-scrollbar max-height="60vh" height="100%">
            <div class="richText" v-html="richTextContent"></div>
        </el-scrollbar>
        <div class="flex-1 flex justify-center items-center bg-white pt-[20px]">
            <el-button type="primary" size="large" @click="showNotice = false">
                我知道了
            </el-button>
        </div>
    </ElDialog>
</template>

<script setup lang="ts">
import { watch, computed } from 'vue'
import { ElDialog } from 'element-plus'
import { useAppStore } from '~/stores/app'
import { NOTICE_KEY } from '@/enums/cacheEnums'
import { isNewDay } from '~/utils/validate'
import {  useVModel } from '@vueuse/core'

const emit = defineEmits(['update:show'])
const props = withDefaults(defineProps<{
    autoShow: boolean
    show: boolean
}>(), {
    autoShow: false,
    show: false
})

const showNotice = useVModel(props, 'show', emit)

const appStore = useAppStore()
const richTextContent = computed(
    () => appStore.getBulletinConfig.bulletin_content
)
const bulletinTitle = computed(() => appStore.getBulletinConfig.bulletin_title)
const isBulletin = computed(() => appStore.getBulletinConfig.is_bulletin)
// 标题显示
const openBulletin = computed(() => appStore.getBulletinConfig.open_bulletin)

watch(
    () => isBulletin.value,
    (val) => {
        if (props.autoShow && val && isNewDay(val, NOTICE_KEY)) {
            showNotice.value = true
        }
    },
    {
        deep: true,
        immediate: true
    }
)
</script>

<style lang="scss" scoped>
::v-deep .richText {
    img {
        display: inline-block;
    }
    ol {
        list-style-type: auto; /* 移除数字序号 */
        margin: 0; /* 移除顶部和底部外边距 */
        padding: revert; /* 移除内部填充 */
        counter-reset: list-item; /* 重置计数器（用于自定义序号） */
    }

    /* 重置 <li> 样式 */
    ol li,
    ul li {
        margin: 0; /* 移除顶部和底部外边距 */
        padding: revert; /* 移除内部填充 */
    }

    /* 重置 <ul> 样式 */
    ul {
        list-style-type: auto; /* 移除实心圆点 */
        margin: 0; /* 移除顶部和底部外边距 */
        padding: revert; /* 移除内部填充 */
    }
}
</style>
