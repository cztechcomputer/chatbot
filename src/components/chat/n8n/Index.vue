<template>
	<div class="flex h-full flex-col">
		<!-- Messages Container with Premium Design -->
		<div class="flex-1 overflow-hidden">
			<div 
				class="h-full overflow-y-auto px-4 py-6 scrollbar-thin scrollbar-thumb-gray-300 scrollbar-track-transparent" 
				id="chat-messages-container"
				ref="messagesContainer"
			>
				<!-- Welcome Message -->
				<div v-if="messages.length === 0" class="flex h-full flex-col items-center justify-center text-center">
					<!-- AI Avatar -->
					<div class="mb-6 flex size-16 items-center justify-center rounded-full bg-gradient-to-br from-primary/20 to-primary/10 backdrop-blur-sm">
						<svg class="size-8 text-primary" fill="currentColor" viewBox="0 0 24 24">
							<path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
						</svg>
					</div>
					
					<h3 class="mb-2 text-xl font-semibold text-gray-900 dark:text-white">
						{{ appConfig.label || 'AI Assistant' }}
					</h3>
					<p class="max-w-sm text-sm text-gray-600 dark:text-gray-400">
						{{ t("helpPrompt") }}
					</p>
					
					<!-- Quick Actions -->
					<div class="mt-6 flex flex-wrap gap-2">
						<button 
							v-for="(suggestion, index) in quickSuggestions" 
							:key="index"
							@click="sendQuickMessage(suggestion)"
							class="rounded-full bg-gray-100 px-4 py-2 text-sm text-gray-700 transition-all duration-200 hover:bg-primary hover:text-white dark:bg-gray-800 dark:text-gray-300 dark:hover:bg-primary"
						>
							{{ suggestion }}
						</button>
					</div>
				</div>

				<!-- Messages -->
				<div v-else class="space-y-6">
					<div 
						v-for="(msg, idx) in messages" 
						:key="idx" 
						class="group message-item"
						:class="msg.role === 'user' ? 'flex justify-end' : 'flex justify-start'"
					>
						<!-- User Message -->
						<div v-if="msg.role === 'user'" class="flex max-w-[85%] items-end gap-2">
							<div class="flex flex-col items-end space-y-1">
								<div class="rounded-2xl rounded-br-md bg-gradient-to-r from-primary to-primary/90 px-4 py-3 text-white shadow-lg">
									<p class="text-sm leading-relaxed">{{ msg.content }}</p>
								</div>
								<span class="text-xs text-gray-500">{{ formatTime(msg.timestamp) }}</span>
							</div>
							<!-- User Avatar -->
							<div class="flex size-8 items-center justify-center rounded-full bg-gradient-to-br from-gray-400 to-gray-500 text-white shadow-sm">
								<svg class="size-4" fill="currentColor" viewBox="0 0 24 24">
									<path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/>
								</svg>
							</div>
						</div>

						<!-- AI Message -->
						<div v-else class="flex max-w-[85%] items-start gap-2">
							<!-- AI Avatar -->
							<div class="flex size-8 items-center justify-center rounded-full bg-gradient-to-br from-primary/20 to-primary/10 text-primary shadow-sm">
								<svg class="size-4" fill="currentColor" viewBox="0 0 24 24">
									<path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
								</svg>
							</div>
							
							<div class="flex flex-col items-start space-y-1">
								<div class="rounded-2xl rounded-bl-md bg-gray-100 px-4 py-3 shadow-lg dark:bg-gray-800">
									<Renderer :content="msg.content" />
								</div>
								<span class="text-xs text-gray-500">{{ formatTime(msg.timestamp) }}</span>
							</div>
						</div>
					</div>
				</div>

				<!-- Typing Indicator -->
				<div v-if="isLoading" class="flex items-start gap-2">
					<!-- AI Avatar -->
					<div class="flex size-8 items-center justify-center rounded-full bg-gradient-to-br from-primary/20 to-primary/10 text-primary shadow-sm">
						<svg class="size-4" fill="currentColor" viewBox="0 0 24 24">
							<path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
						</svg>
					</div>
					
					<div class="rounded-2xl rounded-bl-md bg-gray-100 px-4 py-3 shadow-lg dark:bg-gray-800">
						<Thinking />
					</div>
				</div>
			</div>
		</div>

		<!-- Input Area with Premium Design -->
		<div class="border-t border-gray-200 bg-white/50 p-4 backdrop-blur-sm dark:border-gray-700 dark:bg-gray-900/50">
			<div class="relative mx-auto max-w-2xl">
				<!-- Input Container -->
				<div 
					:class="{ 
						'ring-2 ring-primary/50 shadow-lg': focused,
						'border-gray-300 dark:border-gray-600': !focused
					}" 
					class="relative overflow-hidden rounded-2xl border bg-white transition-all duration-300 dark:bg-gray-800"
				>
					<!-- Textarea -->
					<Textarea 
						:disabled="isLoading" 
						@keydown.enter.exact.prevent="sendMessage(userInput)" 
						v-if="!isLoading" 
						v-model="userInput" 
						:class="focused ? 'h-20' : 'h-12'" 
						class="resize-none border-0 bg-transparent px-4 py-3 text-sm leading-relaxed transition-all duration-300 focus:ring-0 dark:text-white" 
						@blur="focused = false" 
						:placeholder="t('askAnything')" 
						@click="focused = true"
						maxlength="1000"
					/>

					<!-- Character Counter -->
					<div class="absolute bottom-2 right-2 text-xs text-gray-400">
						{{ userInput.length }}/1000
					</div>
				</div>

				<!-- Action Bar -->
				<div class="mt-3 flex items-center justify-between">
					<!-- Left Actions -->
					<div class="flex items-center gap-2">
						<!-- Clear Chat -->
						<button 
							:disabled="isLoading || messages.length === 0" 
							class="flex size-9 items-center justify-center rounded-lg border border-gray-300 bg-white text-gray-600 transition-all duration-200 hover:bg-gray-50 hover:border-gray-400 disabled:opacity-50 disabled:cursor-not-allowed dark:border-gray-600 dark:bg-gray-800 dark:text-gray-400 dark:hover:bg-gray-700" 
							@click="clearChat"
							title="Clear chat"
						>
							<FluentErase24Regular class="size-4" />
						</button>

						<!-- Voice Input (Placeholder for future feature) -->
						<button 
							class="flex size-9 items-center justify-center rounded-lg border border-gray-300 bg-white text-gray-600 transition-all duration-200 hover:bg-gray-50 hover:border-gray-400 dark:border-gray-600 dark:bg-gray-800 dark:text-gray-400 dark:hover:bg-gray-700" 
							title="Voice input (coming soon)"
						>
							<svg class="size-4" fill="currentColor" viewBox="0 0 24 24">
								<path d="M12 14c1.66 0 3-1.34 3-3V5c0-1.66-1.34-3-3-3S9 3.34 9 5v6c0 1.66 1.34 3 3 3z"/>
								<path d="M17 11c0 2.76-2.24 5-5 5s-5-2.24-5-5H5c0 3.53 2.61 6.43 6 6.92V21h2v-3.08c3.39-.49 6-3.39 6-6.92h-2z"/>
							</svg>
						</button>
					</div>

					<!-- Right Actions -->
					<div class="flex items-center gap-2">
						<!-- Send Button -->
						<button 
							:disabled="isLoading || !userInput.trim()" 
							class="flex size-10 items-center justify-center rounded-xl bg-gradient-to-r from-primary to-primary/90 text-white shadow-lg transition-all duration-200 hover:shadow-xl hover:scale-105 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:scale-100" 
							@click="sendMessage(userInput)"
							title="Send message"
						>
							<PaperPlaneIcon class="size-5" />
						</button>
					</div>
				</div>
			</div>
		</div>
	</div>
</template>

<script setup lang="ts">
import { ref, onMounted, nextTick, watch } from "vue";
import { Textarea } from "@/components/ui/textarea";
import { Button } from "@/components/ui/button";
import PaperPlaneIcon from "~icons/fluent/send-24-regular";
import Thinking from "@/components/Thinking.vue";
import { useN8n } from "@/stores/n8n";
import Renderer from "@/components/markdown/Renderer.vue";
import FluentErase24Regular from "~icons/fluent/eraser-24-regular";
import { useI18n } from "vue-i18n";
import { useApp } from "@/stores/App";

const { t } = useI18n();
const { messages, userInput, sendMessage, isLoading, clearChat, initializeChat } = useN8n();
const { appConfig } = useApp();
const focused = ref(false);
const messagesContainer = ref<HTMLElement>();

// Quick suggestions for new users
const quickSuggestions = [
	"Hello! How can you help me?",
	"What can you do?",
	"Tell me a joke",
	"Help me with a task"
];

// Format timestamp
const formatTime = (timestamp?: Date) => {
	if (!timestamp) return '';
	const now = new Date();
	const diff = now.getTime() - timestamp.getTime();
	const minutes = Math.floor(diff / 60000);
	
	if (minutes < 1) return 'Just now';
	if (minutes < 60) return `${minutes}m ago`;
	
	const hours = Math.floor(minutes / 60);
	if (hours < 24) return `${hours}h ago`;
	
	return timestamp.toLocaleDateString();
};

// Send quick message
const sendQuickMessage = (message: string) => {
	userInput.value = message;
	sendMessage(message);
};

// Auto scroll to bottom when new messages arrive
const scrollToBottom = async () => {
	await nextTick();
	if (messagesContainer.value) {
		messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight;
	}
};

// Watch for new messages and scroll
watch(messages, () => {
	scrollToBottom();
}, { deep: true });

onMounted(() => {
	initializeChat();
	scrollToBottom();
});
</script>

<style scoped>
.message-item {
	animation: slideIn 0.3s ease-out;
}

@keyframes slideIn {
	from {
		opacity: 0;
		transform: translateY(10px);
	}
	to {
		opacity: 1;
		transform: translateY(0);
	}
}

/* Custom scrollbar */
.scrollbar-thin::-webkit-scrollbar {
	width: 4px;
}

.scrollbar-thin::-webkit-scrollbar-track {
	background: transparent;
}

.scrollbar-thin::-webkit-scrollbar-thumb {
	background: #d1d5db;
	border-radius: 2px;
}

.scrollbar-thin::-webkit-scrollbar-thumb:hover {
	background: #9ca3af;
}

/* Dark mode scrollbar */
.dark .scrollbar-thin::-webkit-scrollbar-thumb {
	background: #4b5563;
}

.dark .scrollbar-thin::-webkit-scrollbar-thumb:hover {
	background: #6b7280;
}
</style>
