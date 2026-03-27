<template>
    <el-popover placement="right-start" :width="260" trigger="hover">
        <template #reference>
            <slot />
        </template>
        <div class="server-popover" v-if="decorate">
            <div class="qrcode-wrapper">
                <el-image
                    :src="getImageUrl(decorate[0].content.qrcode)"
                    class="qrcode-img"
                ></el-image>
            </div>
            <div class="title" v-if="decorate[0].content.title_status == 1">
                {{ decorate[0].content.title }}
            </div>
            <div
                class="service-time"
                v-if="decorate[0].content.time_status == 1"
            >
                服务时间：{{ decorate[0].content.time }}
            </div>
            <div
                class="mobile"
                v-if="decorate[0].content.mobile_status == 1"
            >
                联系电话：{{ decorate[0].content.mobile }}
            </div>
        </div>
    </el-popover>
</template>

<script lang="ts" setup>
import { getdecorate } from '@/api/index'
import { useAppStore } from '~~/stores/app'

const { getImageUrl } = useAppStore()
const decorate = useState(() => null)

const getServerData = async () => {
    const data = await getdecorate({ id: 3 })
    decorate.value = JSON.parse(data.data)
}

onBeforeMount(() => {
    if (!decorate.value) {
        getServerData()
    }
})
</script>

<style lang="scss" scoped>
.server-popover {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 12px 8px;
}

.qrcode-wrapper {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 12px;
}

.qrcode-img {
    width: 150px;
    height: 150px;
    border-radius: 8px;
}

.title {
    font-size: 15px;
    font-weight: 600;
    color: var(--el-text-color-primary);
    margin-bottom: 8px;
}

.service-time,
.mobile {
    font-size: 13px;
    color: var(--el-text-color-secondary);
    margin: 4px 0;
}
</style>
