<template>
    <div class="balance flex items-center mr-[20px]" v-if="userStore.isLogin">
        <div class="px-[10px] flex py-[6px] text-[#475974]">
            <img src="~/assets/images/chat.png" class="w-[16px] h-[16px] mr-[6px]">
            <div class="balance-item">
                <span>普通对话：{{ userStore?.userInfo?.balance }}条</span>
            </div>
            ；
            <div class="balance-item">
                <span>高级对话：{{ userStore?.userInfo?.high_balance }}条</span>
            </div>
            ；
            <div v-if="appStore.getDrawConfig.is_open" class="balance-item">
                <span>绘画：{{ userStore?.userInfo?.balance_draw }}条</span>
            </div>
        </div>
        <NuxtLink v-if="appStore.getIsShowRecharge" to="/openvip?mode=recharge">
            <div class="recharge-btn">充值</div>
        </NuxtLink>
    </div>
</template>

<script setup lang="ts">
import { useAppStore } from '~/stores/app'
import { useUserStore } from '~/stores/user'
const appStore = useAppStore()
const userStore = useUserStore()
</script>

<style lang="scss" scoped>
.balance {
    background-color: #f9fafc;
    font-size: 12px;
    border-radius: 8px;
    border: 1px solid #feffff;
}

.recharge-btn {
    padding: 3px 10px;
    border-radius: 8px;
    background: linear-gradient(89.14deg, #ffcb58 0%, #f7630e 100%);
    @apply text-sm text-white cursor-pointer;
}
</style>
