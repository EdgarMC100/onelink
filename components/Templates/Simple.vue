<template>
  <main
    class="p-4 h-full w-full space-y-8 pt-12 max-w-lg mx-auto min-h-screen relative"
    :style="backgroundStyle"
  >
    <div class="relative bg-white/80 backdrop-blur-sm rounded-2xl p-6 shadow-xl">
    <div class="text-center">
      <div
        v-if="acc.i"
        class="h-20 w-20 rounded-full overflow-hidden ring ring-slate-200 mx-auto"
      >
        <img
          ref="profileImage"
          :src="acc.i"
          alt="name"
          class="h-full w-full object-cover"
          crossorigin="anonymous"
          @load="onImageLoad"
        />
      </div>
      <h1 v-if="acc.n" class="text-2xl font-bold mt-4 text-slate-800">
        {{ acc.n }}
      </h1>
      <p v-if="acc.d" class="text-sm mt-2 text-slate-600">
        {{ acc.d }}
      </p>
    </div>
    <div
      v-if="!allSocialLinksAreEmpty"
      class="flex items-center justify-center flex-wrap"
    >
      <span v-if="acc.f" class="p-1">
        <a :href="acc.f" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:facebook-logo-duotone" class="h-6 w-6" />
        </a>
      </span>
      <span v-if="acc.t" class="p-1">
        <a :href="acc.t" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:twitter-logo-duotone" class="h-6 w-6" />
        </a>
      </span>
      <span v-if="acc.ig" class="p-1">
        <a :href="acc.ig" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:instagram-logo-duotone" class="h-6 w-6" />
        </a>
      </span>
      <span v-if="acc.m" class="p-1">
        <a :href="acc.m" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:envelope-duotone" class="h-6 w-6" />
        </a>
      </span>
      <span v-if="acc.tg" class="p-1">
        <a :href="acc.tg" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:telegram-logo-duotone" class="h-6 w-6" />
        </a>
      </span>
      <span v-if="acc.w" class="p-1">
        <a :href="`https://wa.me/${acc.w}`" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:whatsapp-logo-duotone" class="h-6 w-6" />
        </a>
      </span>
      <span v-if="acc.y" class="p-1">
        <a :href="acc.y" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:youtube-logo-duotone" class="h-6 w-6" />
        </a>
      </span>
      <span v-if="acc.e" class="p-1">
        <a :href="`mailto:${acc.e}`" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:envelope-duotone" class="h-6 w-6" />
        </a>
      </span>
      <span v-if="acc.gh" class="p-1">
        <a :href="acc.gh" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:github-logo-duotone" class="h-6 w-6" />
        </a>
      </span>
      <span v-if="acc.l" class="p-1">
        <a :href="acc.l" target="_blank" rel="noopener | noreferrer">
          <icon name="ph:linkedin-logo-duotone" class="h-6 w-6" />
        </a>
      </span>
    </div>
    <ul class="space-y-2">
      <ExternalLink
        v-for="(link, id) in acc.ls"
        :label="link.l"
        :icon="link.i"
        :url="link.u"
        :key="id"
      />
    </ul>
    </div>
  </main>
</template>
<script setup>
const props = defineProps({
  acc: {
    type: Object,
    required: true,
  },
});

const profileImage = ref(null);
const gradientColors = ref({
  color1: "rgb(255, 255, 255)",
  color2: "rgb(240, 240, 240)",
});

const onImageLoad = async () => {
  if (!profileImage.value || !process.client) return;

  // TODO(human): Improve error handling for CORS-blocked images (like Google user content URLs)
  // When ColorThief can't read image data, provide a beautiful fallback gradient
  // Consider using colors like rgb(59, 130, 246) to rgb(147, 51, 234) for a nice default
  // Also add a helpful console message explaining why extraction failed
  try {
    // Dynamically import ColorThief only on client-side
    const ColorThiefModule = await import("colorthief");
    // ColorThief might be in default or as a named export
    const ColorThief = ColorThiefModule.default || ColorThiefModule.ColorThief || ColorThiefModule;

    // Check if we got a constructor
    if (typeof ColorThief !== 'function') {
      throw new Error('ColorThief constructor not found');
    }

    const colorThief = new ColorThief();
    const palette = colorThief.getPalette(profileImage.value, 2);

    if (palette && palette.length >= 2) {
      gradientColors.value = {
        color1: `rgb(${palette[0].join(", ")})`,
        color2: `rgb(${palette[1].join(", ")})`,
      };
    }
  } catch (error) {
    console.error("Error extracting colors:", error);
  }
};

const backgroundStyle = computed(() => {
  return {
    background: `linear-gradient(135deg, ${gradientColors.value.color1}, ${gradientColors.value.color2})`,
  };
});
console.log(backgroundStyle.value);
const allSocialLinksAreEmpty = computed(() => {
  return (
    !props.acc.f &&
    !props.acc.t &&
    !props.acc.ig &&
    !props.acc.m &&
    !props.acc.tg &&
    !props.acc.w &&
    !props.acc.y &&
    !props.acc.e &&
    !props.acc.gh &&
    !props.acc.l
  );
});
</script>
<style scoped></style>
