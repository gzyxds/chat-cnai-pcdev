<template>
    <div class="flex items-center py-[10px]">
        <template v-if="chatModel.modelList.length">
            <template v-if="chatModel.billing_is_open * 1">
                <el-select
                    class="flex-1 w-[120px] min-w-[120px] mr-2"
                    v-model="modelListValue"
                    placement="top"
                    filterable
                    @change="handleChangeModelList"
                >
                    <template #prefix v-if="chatModel.currentModel.image">
                        <image-contain
                            :src="chatModel.currentModel.image"
                            width="20px"
                            height="20px"
                        ></image-contain>
                    </template>
                    <el-option
                        v-for="item in chatModel.modelList"
                        :value="item.key"
                        :label="item.alias || item.name"
                        :key="item.key"
                    />
                </el-select>
                <el-select
                    class="flex-1 min-w-[180px]"
                    v-model="value"
                    placement="top"
                    filterable
                    @change="handleChangeModel"
                >
                    <el-option
                        v-for="item in chatModel.currentModel.model_list"
                        :value="item.key"
                        :label="item.alias"
                        :key="item.key"
                    />
                </el-select>
            </template>
            <!--    因为在创作中位置宽度不够放，则隐藏消耗条数，将其放到生成按钮里面    -->
            <template v-if="!isCreate && userStore.isLogin">
                <div
                    class="ml-[10px] text-xs text-[#999999]"
                    v-if="!chatModel?.current?.member_free"
                >
                    <div
                        class="flex flex-col"
                        v-if="chatModel?.current?.balance || chatModel?.current?.high_balance"
                    >
                        <div v-if="chatModel?.current?.balance">
                            消耗
                            <span class="text-primary">{{
                                chatModel?.current?.balance
                            }}</span>
                            条对话次数
                        </div>
                        <div v-if="chatModel?.current?.high_balance">
                            消耗
                            <span class="text-primary">{{
                                chatModel?.current?.high_balance
                            }}</span>
                            条高级对话次数
                        </div>
                    </div>
                    <div class="text-xs text-[#999999]" v-else>免费</div>
                </div>

                <div class="ml-[10px] text-xs text-[#999999]" v-else>
                    会员免费
                </div>
            </template>
        </template>
    </div>
</template>
<script setup lang="ts">
import { getChatModelApi } from "@/api/chat";
import { useUserStore } from "~/stores/user";
import { useVModel } from "@vueuse/core";
import { CHAT_MODEL_KEY } from "~/enums/cacheEnums";

const userStore = useUserStore();
const emit = defineEmits(["update:modelValue", "update:model"]);

const props = defineProps({
    modelValue: {
        type: String,
        default: "",
    },
    isCreate: {
        type: Boolean,
        default: false,
    },
});
const value = useVModel(props, "modelValue", emit);
const modelListValue = ref<string>("");

// 聊天模型数据
const chatModel = reactive({
    billing_is_open: 0,
    current: {
        balance: 1,
        key: "",
        member_free: false,
        model: "",
        default: false,
    } as any,
    currentModel: {
        key: "",
        model: "",
        model_list: [],
        default: false,
    } as any,
    modelList: [] as any[],
});

// 获取聊天模型数据
const getChatModelFunc = async () => {
    try {
        const { billing_is_open, model_list: data } = await getChatModelApi();
        chatModel.billing_is_open = billing_is_open;
        chatModel.modelList = data;
        const cacheModel = useCookie(CHAT_MODEL_KEY);
        // modelIndexes = [0,1] 模型所在索引
        const modelIndexes = findModelIndexes(data, cacheModel.value);
        // 如果有缓存的就使用缓存的模型，不然就使用默认的模型
        if (Array.isArray(modelIndexes)) {
            if (modelIndexes[0] !== -1 && modelIndexes[1] !== -1) {
                chatModel.currentModel = data[modelIndexes[0]];
                chatModel.current =
                    data[modelIndexes[0]].model_list[modelIndexes[1]];
            }
        } else {
            chatModel.currentModel =
                data.find((item: any) => item.default) || data[0];
            chatModel.current =
                chatModel.currentModel.model_list.find(
                    (item: any) => item.default
                ) || chatModel.currentModel.model_list[0];
        }

        modelListValue.value = chatModel.currentModel?.key || "";
        value.value = chatModel.current?.key || "";
        emit("update:model", chatModel.current);
    } catch (error) {
        console.log("获取聊天模型数据错误=>", error);
    }
};

const findModelIndexes = (
    arr: any[],
    keyToFind: string
): [number, number] | undefined => {
    // 判断如果没有值，则返回undefined
    if (!keyToFind) {
        return undefined;
    }
    for (let i = 0; i < arr.length; i++) {
        const modelList = arr[i].model_list;
        for (let j = 0; j < modelList.length; j++) {
            if (modelList[j].key === keyToFind) {
                return [i, j];
            }
        }
    }
    return undefined;
};

const handleChangeModelList = (key: string) => {
    chatModel.currentModel = chatModel.modelList.find(
        (item: any) => item.key == key
    );
    chatModel.current = chatModel.currentModel.model_list[0];
    value.value = chatModel.current?.key;
    emit("update:model", chatModel.current);
};

const handleChangeModel = (key: string) => {
    chatModel.current = chatModel.currentModel.model_list.find(
        (item: any) => item.key == key
    );
    emit("update:model", chatModel.current);
};

getChatModelFunc();
</script>
