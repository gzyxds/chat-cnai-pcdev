<template>
    <div class="home-page">
        <NuxtLayout name="default">
            <div class="chat-container">
                <Chatting
                    ref="chattingRef"
                    v-model:model="chatParams.model"
                    v-model:network="chatParams.network"
                    v-model:plugin="plugins"
                    :content-list="chatContentList"
                    :send-disabled="isReceiving"
                    :selectval="sessionActive"
                    :avatar="appStore.config.chat.chat_logo"
                    :chat-type="1"
                    @close="chatClose"
                    @content-post="contentPost"
                    @clean-chat-log="cleanChatLog"
                    @top="handleTop"
                >
                    <div
                        v-show="hasMoreDialogueRecords && userStore.isLogin"
                        class="h-[40px] py-[10px] text-[#999] text-center cursor-pointer"
                        @click.stop="handleTop"
                    >
                        <template
                            v-if="hasMoreDialogueRecords && userStore.isLogin"
                        >
                            {{
                                dialogueRecordsLoading
                                    ? '正在加载中...'
                                    : '-- 点击加载 --'
                            }}
                        </template>
                    </div>
                    
                    <!-- 空状态 - MiniMax 风格首页 -->
                    <div v-if="!chatContentList.length" class="home-content">
                        <!-- Hero Section -->
                        <div class="hero-section">
                            <h1 class="hero-title">
                                <span class="title-highlight">AI</span>
                                {{ appStore.getChatConfig.chat_title || '智能对话' }}
                            </h1>
                            <p class="hero-subtitle">
                                在这里输入文字，与 AI 进行自然流畅的对话，获取专业、精准的回答
                            </p>
                            
                            <!-- 功能标签 -->
                            <div class="feature-tabs">
                                <div class="feature-tab active">
                                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                        <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
                                    </svg>
                                    <span>智能问答</span>
                                </div>
                                <div class="feature-tab">
                                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                        <path d="M12 19l7-7 3 3-7 7-3-3z"/>
                                        <path d="M18 13l-1.5-7.5L2 2l3.5 14.5L13 18l5-5z"/>
                                        <path d="M2 2l7.586 7.586"/>
                                        <circle cx="11" cy="11" r="2"/>
                                    </svg>
                                    <span>创意写作</span>
                                </div>
                                <div class="feature-tab">
                                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                        <polyline points="16 18 22 12 16 6"/>
                                        <polyline points="8 6 2 12 8 18"/>
                                    </svg>
                                    <span>代码编程</span>
                                </div>
                                <div class="feature-tab">
                                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                        <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/>
                                    </svg>
                                    <span>工具助手</span>
                                </div>
                            </div>
                        </div>

                        <!-- 主要输入引导区域 -->
                        <div class="input-guide-section">
                            <div class="quick-actions">
                                <button class="action-btn" @click="contentPost('请帮我写一封专业的商务邮件')">
                                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                        <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
                                        <polyline points="22,6 12,13 2,6"/>
                                    </svg>
                                    <span>撰写邮件</span>
                                </button>
                                <button class="action-btn" @click="contentPost('请帮我总结这篇文章的核心观点')">
                                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                        <line x1="8" y1="6" x2="21" y2="6"/>
                                        <line x1="8" y1="12" x2="21" y2="12"/>
                                        <line x1="8" y1="18" x2="21" y2="18"/>
                                        <line x1="3" y1="6" x2="3.01" y2="6"/>
                                        <line x1="3" y1="12" x2="3.01" y2="12"/>
                                        <line x1="3" y1="18" x2="3.01" y2="18"/>
                                    </svg>
                                    <span>内容总结</span>
                                </button>
                                <button class="action-btn" @click="contentPost('请帮我检查这段文字的语法错误')">
                                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                        <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/>
                                        <polyline points="22 4 12 14.01 9 11.01"/>
                                    </svg>
                                    <span>文本校对</span>
                                </button>
                                <button class="action-btn" @click="contentPost('请帮我生成一个 Python 数据分析脚本')">
                                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                        <polyline points="16 18 22 12 16 6"/>
                                        <polyline points="8 6 2 12 8 18"/>
                                    </svg>
                                    <span>代码生成</span>
                                </button>
                            </div>
                        </div>

                        <!-- 问题示例区域 -->
                        <div class="examples-section">
                            <div class="section-header">
                                <h2 class="section-title">灵感推荐</h2>
                                <span class="section-desc">发现更多使用场景</span>
                            </div>
                            <ProblemExample @click-item="contentPost" />
                        </div>

                        <!-- 宣传卡片 -->
                        <div class="promo-cards">
                            <div class="promo-card promo-purple">
                                <div class="promo-content">
                                    <h3 class="promo-title">会员专享</h3>
                                    <p class="promo-desc">解锁更多高级功能，享受无限对话体验</p>
                                    <button class="promo-btn">立即开通</button>
                                </div>
                                <div class="promo-decoration">
                                    <div class="deco-circle circle-1"></div>
                                    <div class="deco-circle circle-2"></div>
                                    <div class="deco-circle circle-3"></div>
                                </div>
                            </div>
                            <div class="promo-card promo-orange">
                                <div class="promo-content">
                                    <h3 class="promo-title">限时优惠</h3>
                                    <p class="promo-desc">新用户注册即送免费对话额度</p>
                                    <button class="promo-btn">查看详情</button>
                                </div>
                                <div class="promo-decoration">
                                    <div class="deco-coin"></div>
                                </div>
                            </div>
                        </div>

                        <!-- 能力展示卡片 -->
                        <div class="capabilities-section">
                            <h2 class="section-title-lg">找到属于你的 AI 能力</h2>
                            <div class="capability-grid">
                                <div class="capability-card">
                                    <div class="cap-icon cap-icon-1">
                                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                            <circle cx="12" cy="12" r="3"/>
                                            <path d="M12 1v6m0 6v6m11-7h-6m-6 0H1m15.364-6.364l-4.243 4.243m-4.242 0L3.636 5.636m12.728 12.728l-4.243-4.243m-4.242 0L3.636 18.364"/>
                                        </svg>
                                    </div>
                                    <div class="cap-title">多轮对话</div>
                                    <div class="cap-desc">流畅自然的连续对话体验</div>
                                </div>
                                <div class="capability-card">
                                    <div class="cap-icon cap-icon-2">
                                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                            <path d="M12 2L2 7l10 5 10-5-10-5z"/>
                                            <path d="M2 17l10 5 10-5"/>
                                            <path d="M2 12l10 5 10-5"/>
                                        </svg>
                                    </div>
                                    <div class="cap-title">知识问答</div>
                                    <div class="cap-desc">涵盖各领域的专业知识</div>
                                </div>
                                <div class="capability-card">
                                    <div class="cap-icon cap-icon-3">
                                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                            <rect x="3" y="3" width="18" height="18" rx="2" ry="2"/>
                                            <line x1="3" y1="9" x2="21" y2="9"/>
                                            <line x1="9" y1="21" x2="9" y2="9"/>
                                        </svg>
                                    </div>
                                    <div class="cap-title">文档处理</div>
                                    <div class="cap-desc">支持多种文件格式分析</div>
                                </div>
                                <div class="capability-card">
                                    <div class="cap-icon cap-icon-4">
                                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                            <polyline points="16 18 22 12 16 6"/>
                                            <polyline points="8 6 2 12 8 18"/>
                                        </svg>
                                    </div>
                                    <div class="cap-title">代码编程</div>
                                    <div class="cap-desc">智能代码生成与调试</div>
                                </div>
                                <div class="capability-card">
                                    <div class="cap-icon cap-icon-5">
                                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                            <path d="M12 19l7-7 3 3-7 7-3-3z"/>
                                            <path d="M18 13l-1.5-7.5L2 2l3.5 14.5L13 18l5-5z"/>
                                        </svg>
                                    </div>
                                    <div class="cap-title">创意写作</div>
                                    <div class="cap-desc">文章故事诗歌创作</div>
                                </div>
                                <div class="capability-card">
                                    <div class="cap-icon cap-icon-6">
                                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                            <circle cx="12" cy="12" r="10"/>
                                            <path d="M12 6v6l4 2"/>
                                        </svg>
                                    </div>
                                    <div class="cap-title">快速响应</div>
                                    <div class="cap-desc">毫秒级智能回复生成</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </Chatting>
            </div>
            <TheGuidedPopup ref="guidedPopupRef" />
        </NuxtLayout>
    </div>
</template>

<script setup lang="ts">
import { getchatLog, samplesLists, cleanChat, chatSendText } from '@/api/chat'
import { useUserStore } from '~~/stores/user'
import feedback from '~~/utils/feedback'
import { ElMessageBox } from 'element-plus'
import { useAppStore } from '~/stores/app'
import { isNewDay } from '~/utils/validate'
import { CHAT_LIMIT_KEY, PLUGIN_MODEL_KEY } from '~/enums/cacheEnums'
import { watch } from 'vue'
import ProblemExample from './_components/problem-example.vue'

const userStore = useUserStore()
const appStore = useAppStore()
const router = useRouter()
const route = useRoute()

const chattingRef = ref(null)
const guidedPopupRef = shallowRef()
const chatParams = reactive({
    model: '',
    network: false
})

const plugins = reactive({
    type: '',
    id: '',
    file: {} as any
})

const resetPluginData = () => {
    plugins.file = { url: '' }
}

watch(
    () => plugins.id,
    (val) => {
        if (val == 'gpt-4-all') {
            resetPluginData()
        }
    }
)
const {
    sessionActive,
    sessionAdd,
    currentSession,
    sessionEdit,
    getSessionLists
} = await useSessionList()

await useAsyncData(() => getSessionLists(), {
    default() {
        return []
    },
    immediate: true
})

const chatContentList = ref<any[]>([])
const chatLogParams = reactive({
    type: 1,
    category_id: sessionActive.value,
    page_type: 1,
    page_no: 1,
    page_size: 15
})
const hasMoreDialogueRecords = ref<boolean>(false)
const dialogueRecordsLoading = ref<boolean>(false)

let contentListHeight = 0
const getChatList = async (flag?: boolean) => {
    dialogueRecordsLoading.value = true
    hasMoreDialogueRecords.value = true
    try {
        const chatElement = document.getElementsByClassName('contentList')[0]
        const data = await getchatLog({
            ...chatLogParams,
            page_no: flag ? 1 : chatLogParams.page_no,
            page_size: flag ? 1 : chatLogParams.page_size
        })

        const { page_no, page_size } = chatLogParams
        if (
            page_no * page_size > data.count ||
            chatContentList.value.length / 2 >= data.count
        ) {
            hasMoreDialogueRecords.value = false
        }

        const transformData = data.lists.map((item: any) => {
            if (item.type == 1) {
                return { ...item, from_avatar: userStore.userInfo.avatar }
            } else {
                return {
                    ...item,
                    from_avatar: appStore.config.chat.chat_logo
                }
            }
        })

        if (flag) {
            chatContentList.value.splice(-2, 2)
            chatContentList.value = [...chatContentList.value, ...transformData]
        } else {
            chatContentList.value = [...transformData, ...chatContentList.value]
        }

        await nextTick()
        if (currentSession.value == '新的会话') {
            chatContentList.value = []
            return
        }
        const rect = Object.freeze(chatElement?.getBoundingClientRect())
        if (rect && contentListHeight) {
            chattingRef.value?.scrollTo(rect.height - contentListHeight)
        }
        contentListHeight = rect.height
    } catch (e) {
        console.log('聊天记录错误', e)
    } finally {
        dialogueRecordsLoading.value = false
    }
}

const handleTop = () => {
    if (hasMoreDialogueRecords.value && contentListHeight) {
        chatLogParams.page_no += 1
        getChatList()
    }
}

const { pauseAll } = useAudioPlay()
const isReceiving = ref(false)
const newUserInput = ref<string>('')

const contentPost = async (userInput: any) => {
    if (!userStore.isLogin) return userStore.toggleShowLogin(true)

    if (isReceiving.value) return
    isReceiving.value = true
    if (userStore.userInfo.is_chat_limit && isNewDay(true, CHAT_LIMIT_KEY)) {
        try {
            await ElMessageBox.confirm(
                '已超过会员对话上限次数，继续对话将会消耗账户的对话余额',
                '对话上限提示',
                {
                    showClose: false,
                    confirmButtonText: '继续',
                    cancelButtonText: '关闭'
                }
            )
        } catch (e) {
            isReceiving.value = false
            return
        }
    }
    if (sessionActive.value === 0) {
        await sessionAdd()
    }
    if (currentSession.value === '新的会话') {
        await sessionEdit(sessionActive.value, userInput)
    }
    newUserInput.value = userInput
    chatContentList.value.push({
        type: 1,
        content: userInput,
        from_avatar: userStore.userInfo.avatar,
        file_url: plugins.file.url,
        file_name: plugins.file.name,
        file_type: plugins.type == '' ? 0 : plugins.type == 'image' ? 1 : 2
    })
    const result = reactive({
        type: 2,
        loading: true,
        content: [],
        reasoning: '',
        create_time: ' ',
        from_avatar: appStore.config.chat.chat_logo,
        id: ''
    })
    chatContentList.value.push(result)

    const pluginId = useCookie(PLUGIN_MODEL_KEY)
    pluginId.value = plugins.id

    try {
        await chatSendText(
            {
                question: userInput,
                type: 1,
                category_id: sessionActive.value,
                ...chatParams,
                model: plugins.id ? plugins.id : chatParams.model,
                file: plugins.file.url
            },
            {
                onstart(reader) {
                    streamReader = reader
                    pauseAll()
                },
                onmessage(value) {
                    value
                        .trim()
                        .split('data:')
                        .forEach(async (text) => {
                            if (text !== '') {
                                try {
                                    const dataJson = JSON.parse(text)
                                    const {
                                        id: chatId,
                                        code,
                                        event,
                                        data,
                                        index,
                                        incremental
                                    } = dataJson
                                    if (event == 'error' && code === 101) {
                                        guidedPopupRef.value?.open()
                                    } else if (event == 'error') {
                                        feedback.msgError(data)
                                        chattingRef.value.setInput(
                                            newUserInput.value
                                        )
                                    }

                                    if (data && event !== 'reasoning') {
                                        if (!result.content[index]) {
                                            result.content[index] = ''
                                        }
                                        result.content[index] = incremental
                                            ? result.content[index] + data
                                            : data
                                    }

                                    if (data && event === 'reasoning') {
                                        if (!result.reasoning) {
                                            result.reasoning = ''
                                        }
                                        result.reasoning += data
                                    }

                                    if (event === 'finish') {
                                        result.loading = false
                                        if (plugins.id == 'gpt-4-all') {
                                            resetPluginData()
                                        }
                                        return
                                    }
                                } catch (error) {}
                            }
                        })
                },
                onclose() {
                    isReceiving.value = false
                    setTimeout(async () => {
                        await getChatList(true)
                        await nextTick()
                        chattingRef.value.scrollToBottom()
                    }, 600)
                    userStore.getUser()
                }
            }
        )
    } catch (error) {
        console.log(error)
        isReceiving.value = false
        chattingRef.value.setInput(newUserInput.value)
        chatContentList.value.splice(chatContentList.value.length - 2, 2)
    }

    nextTick(() => {
        chattingRef.value.scrollToBottom()
    })
}

let streamReader: ReadableStreamDefaultReader<Uint8Array> | null = null
const chatClose = (index?: number) => {
    streamReader?.cancel()
    if (index) {
        chatContentList.value[index].loading = false
    }
    isReceiving.value = false
}

const cleanChatLog = async () => {
    await feedback.confirm('确定清空对话？')
    await cleanChat({ type: 1, category_id: sessionActive.value })
    chatContentList.value = []
}

onMounted(async () => {
    if (route.query.cid || route.query.user_sn) {
        const cid: any = useCookie('cid')
        const user_sn: any = useCookie('user_sn')
        cid.value = route.query.cid
        user_sn.value = route.query.user_sn
        await nextTick()
        userStore.checkShare()
    }
    await getChatList()
    await nextTick()
    chattingRef.value.scrollToBottom()
})
watch(sessionActive, async (v1) => {
    chatLogParams.category_id = v1
    chatLogParams.page_no = 1
    chatContentList.value = []
    contentListHeight = 0
    chatClose()
    await getChatList()
    await nextTick()
    chattingRef.value.scrollToBottom()
})

definePageMeta({
    layout: false
})
</script>

<style lang="scss" scoped>
.home-page {
    height: 100%;
    width: 100%;
}

.chat-container {
    height: 100%;
    width: 100%;
    display: flex;
    padding-left: 16px;
}

.home-content {
    width: 100%;
    max-width: 1600px;
    margin: 0 auto;
    padding: 60px 80px 60px;
    overflow-y: auto;
}

/* ========== Hero Section ========== */
.hero-section {
    text-align: center;
    padding: 40px 0 60px;
}

.hero-title {
    font-size: 48px;
    font-weight: 700;
    color: var(--el-text-color-primary);
    margin-bottom: 16px;
    letter-spacing: -0.5px;
    
    .title-highlight {
        background: linear-gradient(135deg, #7c5cff 0%, #9b7ff5 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
    }
}

.hero-subtitle {
    font-size: 16px;
    color: var(--el-text-color-secondary);
    max-width: 560px;
    margin: 0 auto;
    line-height: 1.6;
}

/* ========== Feature Tabs ========== */
.feature-tabs {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin-top: 32px;
    flex-wrap: wrap;
}

.feature-tab {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px 18px;
    background: #fff;
    border: 1px solid #e8e8eb;
    border-radius: 24px;
    font-size: 14px;
    color: var(--el-text-color-regular);
    cursor: pointer;
    transition: all 0.25s ease;
    
    svg {
        width: 18px;
        height: 18px;
        stroke: var(--el-text-color-secondary);
    }
    
    &:hover {
        border-color: #d0d0d5;
        transform: translateY(-1px);
    }
    
    &.active {
        background: linear-gradient(135deg, #7c5cff 0%, #9b7ff5 100%);
        border-color: transparent;
        color: #fff;
        
        svg {
            stroke: #fff;
        }
    }
}

/* ========== Input Guide Section ========== */
.input-guide-section {
    margin: 40px 0;
}

.quick-actions {
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
}

.action-btn {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 12px 20px;
    background: #fff;
    border: 1px solid #e8e8eb;
    border-radius: 12px;
    font-size: 14px;
    color: var(--el-text-color-regular);
    cursor: pointer;
    transition: all 0.25s ease;
    
    svg {
        width: 18px;
        height: 18px;
        stroke: var(--el-text-color-secondary);
    }
    
    &:hover {
        border-color: #7c5cff;
        background: rgba(124, 92, 255, 0.04);
        transform: translateY(-2px);
        box-shadow: 0 8px 24px rgba(124, 92, 255, 0.12);
        
        svg {
            stroke: #7c5cff;
        }
    }
}

/* ========== Examples Section ========== */
.examples-section {
    margin: 60px 0;
    padding: 40px;
    background: linear-gradient(145deg, #f8f9fc 0%, #f0f2f8 100%);
    border-radius: 20px;
}

.section-header {
    text-align: center;
    margin-bottom: 32px;
}

.section-title {
    font-size: 20px;
    font-weight: 600;
    color: var(--el-text-color-primary);
    margin-bottom: 8px;
}

.section-desc {
    font-size: 14px;
    color: var(--el-text-color-secondary);
}

/* ========== Promo Cards ========== */
.promo-cards {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
    margin: 50px 0;
}

.promo-card {
    position: relative;
    padding: 32px;
    border-radius: 20px;
    overflow: hidden;
    cursor: pointer;
    transition: all 0.3s ease;
    
    &:hover {
        transform: translateY(-4px);
        box-shadow: 0 16px 48px rgba(0, 0, 0, 0.12);
    }
}

.promo-purple {
    background: linear-gradient(135deg, #7c5cff 0%, #9b7ff5 50%, #b59ff0 100%);
    color: #fff;
}

.promo-orange {
    background: linear-gradient(135deg, #ff9a2e 0%, #ffb547 50%, #ffc96b 100%);
    color: #fff;
}

.promo-content {
    position: relative;
    z-index: 1;
}

.promo-title {
    font-size: 24px;
    font-weight: 700;
    margin-bottom: 8px;
}

.promo-desc {
    font-size: 14px;
    opacity: 0.9;
    margin-bottom: 20px;
}

.promo-btn {
    padding: 10px 24px;
    background: rgba(255, 255, 255, 0.2);
    border: 1px solid rgba(255, 255, 255, 0.4);
    border-radius: 20px;
    color: #fff;
    font-size: 14px;
    cursor: pointer;
    transition: all 0.25s ease;
    
    &:hover {
        background: rgba(255, 255, 255, 0.3);
        border-color: rgba(255, 255, 255, 0.6);
    }
}

.promo-decoration {
    position: absolute;
    top: 0;
    right: 0;
    width: 180px;
    height: 180px;
    pointer-events: none;
}

.deco-circle {
    position: absolute;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.15);
}

.circle-1 {
    width: 100px;
    height: 100px;
    top: -30px;
    right: 20px;
}

.circle-2 {
    width: 60px;
    height: 60px;
    top: 40px;
    right: 80px;
}

.circle-3 {
    width: 40px;
    height: 40px;
    top: 80px;
    right: 10px;
}

.deco-coin {
    position: absolute;
    top: 20px;
    right: 30px;
    width: 80px;
    height: 80px;
    background: rgba(255, 255, 255, 0.2);
    border-radius: 50%;
}

/* ========== Capabilities Section ========== */
.capabilities-section {
    padding: 60px 0 40px;
}

.section-title-lg {
    font-size: 24px;
    font-weight: 600;
    color: var(--el-text-color-primary);
    text-align: center;
    margin-bottom: 40px;
}

.capability-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 16px;
}

.capability-card {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    padding: 24px 16px;
    background: var(--el-bg-color);
    border: 1px solid var(--el-border-color-lighter);
    border-radius: 16px;
    cursor: pointer;
    transition: all 0.3s ease;

    &:hover {
        border-color: var(--el-color-primary);
        background: var(--el-color-primary-light-9);
        transform: translateY(-4px);
        box-shadow: 0 12px 32px rgba(var(--el-color-primary-rgb, 24, 191, 208), 0.1);
    }
}

.cap-icon {
    width: 56px;
    height: 56px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 14px;
    margin-bottom: 16px;

    svg {
        width: 30px;
        height: 30px;
    }
}

.cap-icon-1 { background: var(--el-color-primary-light-9); svg { stroke: var(--el-color-primary); } }
.cap-icon-2 { background: var(--el-color-success-light-9, rgba(52, 168, 136, 0.1)); svg { stroke: var(--el-color-success, #34a888); } }
.cap-icon-3 { background: var(--el-color-warning-light-9, rgba(255, 154, 46, 0.1)); svg { stroke: var(--el-color-warning, #ff9a2e); } }
.cap-icon-4 { background: var(--el-color-info-light-9, rgba(41, 128, 185, 0.1)); svg { stroke: var(--el-color-info, #2980b9); } }
.cap-icon-5 { background: var(--el-color-danger-light-9, rgba(231, 76, 60, 0.1)); svg { stroke: var(--el-color-danger, #e74c3c); } }
.cap-icon-6 { background: var(--el-color-primary-light-9); svg { stroke: var(--el-color-primary); } }

.cap-title {
    font-size: 14px;
    font-weight: 600;
    color: var(--el-text-color-primary);
    margin-bottom: 6px;
}

.cap-desc {
    font-size: 12px;
    color: var(--el-text-color-secondary);
    line-height: 1.4;
}

/* ========== Responsive ========== */
@media (max-width: 1800px) {
    .capability-grid {
        grid-template-columns: repeat(5, 1fr);
    }
}

@media (max-width: 1400px) {
    .capability-grid {
        grid-template-columns: repeat(4, 1fr);
    }
}

@media (max-width: 1024px) {
    .home-content {
        padding: 36px 32px 48px;
    }
    
    .promo-cards {
        grid-template-columns: 1fr;
    }
    
    .capability-grid {
        grid-template-columns: repeat(3, 1fr);
    }
}

@media (max-width: 768px) {
    .home-content {
        padding: 24px 20px 32px;
    }
    
    .hero-title {
        font-size: 36px;
    }
    
    .hero-subtitle {
        font-size: 14px;
    }
    
    .capability-grid {
        grid-template-columns: repeat(2, 1fr);
    }
    
    .examples-section {
        padding: 28px 20px;
    }
}
</style>
