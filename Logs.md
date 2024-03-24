## Useful links

[https://github.com/area17/awesome-twill?tab=readme-ov-file](https://github.com/area17/awesome-twill?tab=readme-ov-file)

[https://blade-ui-kit.com/docs/0.x/introduction](https://blade-ui-kit.com/docs/0.x/introduction)

## Dev log

### 2024-03-20

I've started this project to build a simple-for-the-user CMS for my sister in law for her web presence. This is my first experience using Twill and I'm utilizing this space to document where I'm at and what I'm working on for future reference. Went through the series [here](https://tech.codivores.com/series/laravel-twill-inertia) and ended up with a functional CMS, utilizing Inertia and Vue, for the front end rendering. I'm a TALL stack cat so Inertia/Vue isn't ideal, but I thought, "This is fine. Might be an interesting learning opportunity."

BUT now I've ended up in a situation where I have a controller at `app/View/Components/Twill/Blocks/Common/Title.php`, a Vue component at `resources/views/Components/Theme/Block/Common/Title.vue`, AND if I want to get the drag and drop live preview editor to work, a blade component to mimic the Vue component at `resources/views/site/blocks/title.blade.php`.

resources/views/Components/Theme/Block/Common/Title.vue
```
<script setup lang="ts">
defineOptions({
    name: "BlockCommonTitle",
});

interface Props {
    block: Model.Block & PropsBlock
}

type PropsBlock = {
    content: {
        title?: string | null
    }
};

defineProps<Props>()
</script>

<template>
    <h1 v-if="block.content?.title && block.position == 1" v-html="block.content.title"
        class="text-center text-4xl font-semibold text-gray-900"></h1>
    <h2 v-if="block.content?.title && block.position != 1" v-html="block.content.title"
        class="text-center text-3xl font-semibold text-gray-900"></h2>
</template>
```

resources/views/site/blocks/title.blade.php
```
@if ($block->position == 1)
    <h1 class="text-center text-4xl font-semibold text-gray-900">{{ $block->translatedInput('title') }}</h1>
@else
    <h2 class="text-center text-3xl font-semibold text-gray-900">{{ $block->translatedInput('title') }}</h2>
@endif
```

I hate this. I just KNOW this can be done with one blade file and Alpine/Livewire for the fanciness on the front end as it's needed. Not to mention the fuckery needed to get Inertia to work with the Preview mode (see [here](https://tech.codivores.com/ltivt-9-laravel-twill-preview-with-inertia?source=more_series_bottom_blogs)). So that's where I'm at and what I'm working on, making it TALL.

Just to document next steps, this is my rough roadmap:
1. Make it TALL/hash out the initial layout theme (hopefully I'll get assets soon)
2. Go through other links on the awesome twill repo, and get a gameplan for initial pulled in components, capsules, blocks, etc and custom dev ones.
3. Dev/configure components necessary for launch. I'm thinking homepage, page, galleries, about/contact me
4. Initial Launch (ETA TBD)
5. More dev
6. Get fancy and make all this a package :)

### 2024-03-23

Got the changes done for TALL stack and have merged the restart branch into main. That's it no more restarting. Installed Blade UI Kit to make my life easier (docs linked at top). On to the theme!