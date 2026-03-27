<template>
    <div class="problem-example-wrapper">
        <div class="examples-grid">
            <div
                v-for="item in sliceData"
                :key="item.id"
                class="example-category"
            >
                <div class="category-header">
                    <div class="category-icon">
                        <img
                            v-if="item.image"
                            :src="item.image"
                            :alt="item.name"
                        />
                        <span v-else class="icon-placeholder">
                            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                <path d="M12 2L2 7l10 5 10-5-10-5z"/>
                                <path d="M2 17l10 5 10-5"/>
                                <path d="M2 12l10 5 10-5"/>
                            </svg>
                        </span>
                    </div>
                    <div class="category-name">{{ item.name }}</div>
                </div>
                <div class="example-list">
                    <div
                        v-for="sample in slice3InData(item.sample)"
                        :key="sample.id"
                        class="example-item"
                        @click="clickItem(sample.content)"
                    >
                        <div class="example-content">
                            <span class="example-dot"></span>
                            <span class="example-text line-clamp-2">
                                {{ sample.content }}
                            </span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="view-more-wrapper" v-if="isShowMore">
            <Popup
                ref="popupRef"
                title="问题示例"
                width="700"
                confirmButtonText=""
                cancelButtonText=""
            >
                <template #trigger>
                    <el-button class="view-more-btn">
                        <span>查看更多</span>
                        <svg class="btn-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <path d="M5 12h14M12 5l7 7-7 7"/>
                        </svg>
                    </el-button>
                </template>
                <div class="popup-content">
                    <el-tabs v-model="currentTab" class="example-tabs">
                        <el-tab-pane
                            v-for="(item, index) in exampleList"
                            :label="item.name"
                            :name="index"
                            :key="item.id"
                        >
                            <div class="tab-panel">
                                <el-scrollbar>
                                    <div>
                                        <template v-if="item.sample">
                                            <div
                                                v-for="sample in item.sample"
                                                :key="sample.id"
                                                class="popup-example-item"
                                                @click="clickItem(sample.content)"
                                            >
                                                <span class="popup-example-dot"></span>
                                                <span class="popup-example-text line-clamp-2">
                                                    {{ sample.content }}
                                                </span>
                                            </div>
                                        </template>
                                        <template v-else>
                                            <div class="empty-state">
                                                <u-empty
                                                    text="暂无数据"
                                                    mode="data"
                                                ></u-empty>
                                            </div>
                                        </template>
                                    </div>
                                </el-scrollbar>
                            </div>
                        </el-tab-pane>
                    </el-tabs>
                </div>
            </Popup>
        </div>
    </div>
</template>

<script lang="ts" setup>
import { samplesLists } from '@/api/chat'

const emit = defineEmits<{
    (event: 'click-item', value: string): void
}>()

const { data: exampleList } = await useAsyncData(() =>
    samplesLists({ type: 1 })
)
const currentTab = ref(0)
const num = 3
const slice3InData = (data: any[]) => {
    return data.slice(0, num)
}
const popupRef = shallowRef()
const sliceData = computed(() => {
    return slice3InData(exampleList.value || [])
})

const isShowMore = computed(() => {
    if (exampleList.value?.length > num) {
        return true
    }
    if (exampleList.value?.some((item) => item.sample.length > num)) {
        return true
    }
    return false
})

const clickItem = (value: string) => {
    popupRef.value?.close()
    emit('click-item', value)
}
</script>

<style lang="scss" scoped>
.problem-example-wrapper {
    max-width: 1000px;
    margin: 0 auto;
}

/* ========== Examples Grid ========== */
.examples-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}

.example-category {
    background: #fff;
    border: 1px solid #e8e8eb;
    border-radius: 16px;
    padding: 24px;
    transition: all 0.3s ease;
    
    &:hover {
        border-color: #d0d0d5;
        box-shadow: 0 8px 24px rgba(0, 0, 0, 0.06);
    }
}

.category-header {
    display: flex;
    align-items: center;
    margin-bottom: 18px;
}

.category-icon {
    width: 44px;
    height: 44px;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-right: 14px;
    background: linear-gradient(135deg, rgba(124, 92, 255, 0.08) 0%, rgba(155, 127, 245, 0.05) 100%);
    flex-shrink: 0;
    
    img {
        width: 24px;
        height: 24px;
        object-fit: contain;
    }
    
    .icon-placeholder {
        display: flex;
        align-items: center;
        justify-content: center;
        
        svg {
            width: 22px;
            height: 22px;
            stroke: #7c5cff;
        }
    }
}

.category-name {
    font-size: 16px;
    font-weight: 600;
    color: var(--el-text-color-primary);
}

.example-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.example-item {
    padding: 14px 16px;
    background: #fafbfc;
    border: 1px solid transparent;
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.25s ease;
    
    &:hover {
        background: #fff;
        border-color: #e8e8eb;
        box-shadow: 0 4px 16px rgba(0, 0, 0, 0.06);
        transform: translateX(4px);
    }
}

.example-content {
    display: flex;
    align-items: flex-start;
    gap: 12px;
}

.example-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: #7c5cff;
    flex-shrink: 0;
    margin-top: 7px;
}

.example-text {
    font-size: 14px;
    color: var(--el-text-color-regular);
    line-height: 1.6;
    flex: 1;
}

/* ========== View More Button ========== */
.view-more-wrapper {
    display: flex;
    justify-content: center;
    margin-top: 28px;
}

.view-more-btn {
    padding: 11px 32px;
    font-size: 14px;
    color: #7c5cff;
    background: rgba(124, 92, 255, 0.06);
    border: 1px solid rgba(124, 92, 255, 0.2);
    border-radius: 24px;
    display: flex;
    align-items: center;
    gap: 6px;
    transition: all 0.25s ease;
    cursor: pointer;
    font-weight: 500;
    
    &:hover {
        background: rgba(124, 92, 255, 0.12);
        border-color: rgba(124, 92, 255, 0.4);
        transform: translateY(-2px);
        box-shadow: 0 8px 24px rgba(124, 92, 255, 0.15);
    }
    
    .btn-arrow {
        width: 16px;
        height: 16px;
        stroke: #7c5cff;
        transition: transform 0.25s ease;
    }
    
    &:hover .btn-arrow {
        transform: translateX(4px);
    }
}

/* ========== Popup Styles ========== */
.popup-content {
    padding: 4px 0;
}

.example-tabs {
    :deep(.el-tabs__header) {
        margin: 0 20px;
        padding: 0;
        
        .el-tabs__item {
            font-size: 14px;
            padding: 14px 0;
            margin-right: 28px;
            color: var(--el-text-color-regular);
            
            &.is-active {
                color: #7c5cff;
                font-weight: 600;
            }
        }
        
        .el-tabs__nav-wrap::after {
            background-color: #e8e8eb;
        }
        
        .el-tabs__active-bar {
            background: linear-gradient(90deg, #7c5cff 0%, #9b7ff5 100%);
            height: 3px;
            border-radius: 3px;
        }
    }
    
    :deep(.el-tabs__content) {
        padding: 20px 20px 4px;
    }
}

.tab-panel {
    height: 300px;
}

.popup-example-item {
    padding: 16px 18px;
    margin-bottom: 12px;
    background: #fafbfc;
    border: 1px solid transparent;
    border-radius: 12px;
    cursor: pointer;
    display: flex;
    align-items: flex-start;
    gap: 12px;
    transition: all 0.25s ease;
    
    &:hover {
        background: #fff;
        border-color: #e8e8eb;
        box-shadow: 0 4px 16px rgba(0, 0, 0, 0.06);
        transform: translateX(4px);
    }
}

.popup-example-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: #7c5cff;
    flex-shrink: 0;
    margin-top: 7px;
}

.popup-example-text {
    font-size: 14px;
    color: var(--el-text-color-regular);
    line-height: 1.6;
    flex: 1;
}

.empty-state {
    padding: 60px 0;
}

/* ========== Responsive ========== */
@media (max-width: 1024px) {
    .examples-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 768px) {
    .examples-grid {
        grid-template-columns: 1fr;
        gap: 16px;
    }
    
    .example-category {
        padding: 20px;
    }
}
</style>
