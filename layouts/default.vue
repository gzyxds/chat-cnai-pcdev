<template>
    <el-container
        class="layout-default bg-page h-full"
        :class="{ 'hide-session-layout': hideSession }"
        :style="[{ height: `${windowHeight == 'Infinity' ? '100vh' : windowHeight + 'px'}` }]"
    >
        <el-container class="min-h-0">
            <el-aside width="auto">
                <LayoutAside>
                    <template v-if="$slots?.panel && !hideSession" #panel>
                        <slot name="panel" />
                    </template>
                </LayoutAside>
            </el-aside>
            <el-container>
                <el-header height="auto" style="padding: 0">
                    <LayoutHeader />
                </el-header>
                <el-main class="scrollbar" style="padding: 0">
                    <LayoutMain>
                        <template v-if="$slots?.mainLeft" #mainLeft>
                            <div class="pl-[12px]">
                                <slot name="mainLeft" />
                            </div>
                        </template>
                        <slot />
                        <template v-if="$slots?.mainRight" #mainRight>
                            <slot name="mainRight" />
                        </template>
                    </LayoutMain>
                    <!-- <ToLogin class="h-full" v-else /> -->
                </el-main>
<!--                <el-footer height="auto" v-if="showFooter">-->
<!--                    <LayoutFooter />-->
<!--                </el-footer>-->
            </el-container>
        </el-container>

        <LayoutAccount v-if="userStore.showLogin" />
        <NoticePopup v-model:show="showNotice" autoShow></NoticePopup>
    </el-container>
</template>
<script lang="ts" setup>
import { ElContainer, ElAside, ElMain, ElHeader, ElFooter } from 'element-plus'
import LayoutHeader from './components/header/index.vue'
import LayoutMain from './components/main/index.vue'
import LayoutFooter from './components/footer/index.vue'
import LayoutAccount from './components/account/index.vue'
import LayoutAside from './components/aside/index.vue'
import NoticePopup from './components/notice/index.vue'

import { useUserStore } from '~~/stores/user'
import ToLogin from './components/account/to-login.vue'
import { useWindowSize } from '@vueuse/core'
import { useRoute } from 'vue-router'

const showNotice = ref(false)
const userStore = useUserStore()
const route = useRoute()
const { height: windowHeight } = useWindowSize({
    includeScrollbar: false
})

// 首页隐藏会话历史面板
const hideSession = computed(() => {
    return route.path === '/'
})
</script>
<style lang="scss" scoped>
.hide-session-layout {
    .el-aside {
        width: auto !important;
    }
}
</style>
