<template>
	<!-- Floating Chat Button with Premium Design -->
	<div 
		class="fixed bottom-6 right-6 z-50 transition-all duration-300 ease-out hover:scale-110"
		:class="{ 'opacity-0 pointer-events-none': show }"
	>
		<div 
			class="group relative cursor-pointer"
			@click="show = !show"
		>
			<!-- Main Button -->
			<div class="relative size-16 rounded-2xl bg-gradient-to-br from-primary via-primary/90 to-primary/80 p-4 shadow-2xl shadow-primary/30 backdrop-blur-sm transition-all duration-300 hover:shadow-primary/50">
				<span class="flex h-full select-none items-center justify-center text-2xl text-white transition-transform duration-300 group-hover:scale-110">
					<Question v-if="!show" class="size-8" />
					<Close v-else class="size-8" />
				</span>
			</div>
			
			<!-- Pulse Animation -->
			<div class="absolute inset-0 rounded-2xl bg-gradient-to-br from-primary/30 to-primary/10 animate-ping"></div>
			
			<!-- Tooltip -->
			<div class="absolute bottom-full right-0 mb-3 hidden rounded-lg bg-neutral-900 px-3 py-2 text-sm text-white shadow-lg group-hover:block">
				{{ appConfig.label || 'Chat with AI' }}
				<div class="absolute top-full right-4 h-0 w-0 border-l-4 border-r-4 border-t-4 border-transparent border-t-neutral-900"></div>
			</div>
		</div>
	</div>

	<!-- Chat Window with Premium Design -->
	<div 
		v-if="show" 
		:class="[
			isMaximized 
				? 'inset-4 rounded-2xl' 
				: 'bottom-24 right-6 h-[600px] w-96 rounded-2xl shadow-2xl', 
			'fixed overflow-hidden bg-white/95 backdrop-blur-xl border border-white/20 transition-all duration-500 ease-out'
		]"
		:style="{ 
			transform: show ? 'translateY(0) scale(1)' : 'translateY(20px) scale(0.95)',
			opacity: show ? 1 : 0
		}"
	>
		<!-- Premium Header -->
		<div class="relative flex h-14 items-center justify-between bg-gradient-to-r from-primary via-primary/95 to-primary/90 px-6 py-3 shadow-lg">
			<!-- Left side -->
			<div class="flex items-center gap-3">
				<!-- AI Avatar -->
				<div class="flex size-8 items-center justify-center rounded-full bg-white/20 backdrop-blur-sm">
					<svg class="size-5 text-white" fill="currentColor" viewBox="0 0 24 24">
						<path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
					</svg>
				</div>
				
				<!-- Title and Status -->
				<div class="flex flex-col">
					<h1 class="text-sm font-semibold text-white">{{ appConfig.label || 'AI Assistant' }}</h1>
					<div class="flex items-center gap-1">
						<div class="size-2 rounded-full bg-green-400 animate-pulse"></div>
						<span class="text-xs text-white/80">Online</span>
					</div>
				</div>
			</div>

			<!-- Right side - Controls -->
			<div class="flex items-center gap-2">
				<!-- Dark Mode Toggle -->
				<button 
					class="flex size-8 cursor-pointer items-center justify-center rounded-lg text-white/80 transition-all duration-200 hover:bg-white/15 hover:text-white" 
					@click="toggleDark()"
					title="Toggle theme"
				>
					<svg v-if="!isDark" class="size-5" fill="currentColor" viewBox="0 0 24 24">
						<path d="M12 3c.132 0 .263 0 .393 0a7.5 7.5 0 0 0 7.92 12.446a9 9 0 1 1 -8.313 -12.454z"/>
					</svg>
					<svg v-else class="size-5" fill="currentColor" viewBox="0 0 24 24">
						<path d="M12 2.25a.75.75 0 0 1 .75.75v2.25a.75.75 0 0 1 -1.5 0V3a.75.75 0 0 1 .75 -0.75ZM7.5 12a4.5 4.5 0 1 1 9 0 4.5 4.5 0 0 1 -9 0ZM18.894 6.166a.75.75 0 0 0 -1.06 -1.06l-1.591 1.59a.75.75 0 1 0 1.06 1.061l1.591 -1.59ZM21.75 12a.75.75 0 0 1 -0.75.75h-2.25a.75.75 0 0 1 0 -1.5H21a.75.75 0 0 1 .75.75ZM17.834 18.894a.75.75 0 0 0 1.06 -1.06l-1.59 -1.591a.75.75 0 1 0 -1.061 1.06l1.59 1.591ZM12 18a.75.75 0 0 1 .75.75V21a.75.75 0 0 1 -1.5 0v-2.25A.75.75 0 0 1 12 18ZM7.758 17.303a.75.75 0 0 0 -1.061 -1.06l-1.591 1.59a.75.75 0 0 0 1.06 1.061l1.591 -1.59ZM6 12a.75.75 0 0 1 -0.75.75H3a.75.75 0 0 1 0 -1.5h2.25A.75.75 0 0 1 6 12ZM6.697 7.757a.75.75 0 0 0 1.06 -1.06l-1.59 -1.591a.75.75 0 0 0 -1.061 1.06l1.59 1.591Z"/>
					</svg>
				</button>

				<!-- Settings -->
				<button 
					class="flex size-8 cursor-pointer items-center justify-center rounded-lg text-white/80 transition-all duration-200 hover:bg-white/15 hover:text-white"
					title="Settings"
				>
					<svg class="size-5" fill="currentColor" viewBox="0 0 24 24">
						<path d="M12 15a3 3 0 1 0 0 -6 3 3 0 0 0 0 6Z"/>
						<path fill-rule="evenodd" d="M1.323 11.447C2.811 6.976 7.028 3.75 12.001 3.75c4.97 0 9.185 3.223 10.675 7.69.12.362.12.752 0 1.113-1.487 4.471-5.705 7.697-10.677 7.697-4.973 0-9.186-3.223-10.675-7.69a1.762 1.762 0 0 1 0 -1.113ZM17.25 12a5.25 5.25 0 1 1 -10.5 0 5.25 5.25 0 0 1 10.5 0Z" clip-rule="evenodd"/>
					</svg>
				</button>

				<!-- Maximize/Minimize -->
				<button 
					class="flex size-8 cursor-pointer items-center justify-center rounded-lg text-white/80 transition-all duration-200 hover:bg-white/15 hover:text-white" 
					@click="isMaximized = !isMaximized"
					:title="isMaximized ? 'Minimize' : 'Maximize'"
				>
					<Maximize v-if="!isMaximized" class="size-5" />
					<ShrinkIcon v-else class="size-5" />
				</button>

				<!-- Close -->
				<button 
					class="flex size-8 cursor-pointer items-center justify-center rounded-lg text-white/80 transition-all duration-200 hover:bg-red-500/20 hover:text-red-300" 
					@click="show = false"
					title="Close chat"
				>
					<Close class="size-5" />
				</button>
			</div>
		</div>

		<!-- Chat Content -->
		<div class="h-[calc(100%-56px)] overflow-hidden">
			<template v-if="appConfig.mode === 'n8n'">
				<ChatN8n />
			</template>
		</div>
	</div>

	<!-- Toaster -->
	<Toaster />
</template>

<script setup lang="ts">
import Toaster from "@/components/ui/toast/Toaster.vue";
import Maximize from "~icons/flowbite/expand-outline";
import Question from "~icons/proicons/question";
import Close from "~icons/material-symbols/close-rounded";
import ShrinkIcon from "~icons/lucide/shrink";

import ChatN8n from "@/components/chat/n8n/Index.vue";

import { useDark, useToggle } from "@vueuse/core";
import { useApp } from "@/stores/App";
import { onBeforeMount } from "vue";

// import SunIcon from "~icons/mdi/weather-sunny";
// import MoonIcon from "~icons/mdi/weather-night";
// import SettingsIcon from "~icons/ic/round-settings";

const { isMaximized, show, appConfig } = useApp();

const props = defineProps({ 
	label: String, 
	description: String, 
	token: String, 
	organisationId: String, 
	assistant: String, 
	hostname: String, 
	mode: String, 
	openOnStart: String,
	initialMessage: String,
	// Custom color scheme props (max 10 colors)
	primaryColor: String,
	secondaryColor: String,
	backgroundColor: String,
	textColor: String,
	accentColor: String,
	surfaceColor: String,
	borderColor: String,
	successColor: String,
	warningColor: String,
	errorColor: String
});

const isDark = useDark();
const toggleDark = useToggle(isDark);

type Mode = "n8n"; // to be extended later

const parseMode = (input?: string): Mode => {
	console.log("input", input);
	if (input && input === "n8n") {
		return input;
	} else {
		return "n8n";
	}
};
const parsedMode = parseMode(props.mode);

onBeforeMount(() => {
	show.value = props.openOnStart === "true";
	appConfig.value = {
		label: props.label ?? "",
		description: props.description ?? "",
		hostname: props.hostname ?? "",
		mode: parsedMode,
		initialMessage: props.initialMessage ?? "",
	};
	console.log("appConfig", JSON.stringify(appConfig.value, null, 2));
});
</script>
