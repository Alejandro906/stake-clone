<script setup>
const games = [
    {
        gameImg: "https://mediumrare.imgix.net/73754d4bf421b78fbd3895bbc7890d379797588cb699d6cbe47f3656aa93613b?w=360&h=472&fit=min&auto=format",
        playing: "421"
    },
    {
        gameImg: "https://mediumrare.imgix.net/c8ea46eb5de5160e3605e592e54985022fb4281c11c7209332316c84d2ea65af?w=360&h=472&fit=min&auto=format",
        playing: "203"
    },
    {
        gameImg: "https://mediumrare.imgix.net/c064ef9ce4a6caedeca1d76665b5ae31df2147ef84c0f0f8288556dfa94478f4?w=360&h=472&fit=min&auto=format",
        playing: "367"
    },
    {
        gameImg: "https://mediumrare.imgix.net/14d5410c6cf4c303d291262a10e949dc14b0ac2eca2a7a730b0401919c01358e?w=360&h=472&fit=min&auto=format",
        playing: "121"
    },
    {
        gameImg: "https://mediumrare.imgix.net/73754d4bf421b78fbd3895bbc7890d379797588cb699d6cbe47f3656aa93613b?w=360&h=472&fit=min&auto=format",
        playing: "421"
    },
    {
        gameImg: "https://mediumrare.imgix.net/c8ea46eb5de5160e3605e592e54985022fb4281c11c7209332316c84d2ea65af?w=360&h=472&fit=min&auto=format",
        playing: "203"
    },
    {
        gameImg: "https://mediumrare.imgix.net/c064ef9ce4a6caedeca1d76665b5ae31df2147ef84c0f0f8288556dfa94478f4?w=360&h=472&fit=min&auto=format",
        playing: "367"
    },
    {
        gameImg: "https://mediumrare.imgix.net/14d5410c6cf4c303d291262a10e949dc14b0ac2eca2a7a730b0401919c01358e?w=360&h=472&fit=min&auto=format",
        playing: "121"
    },
]
</script>

<template>
    <!-- grid -->
    <div class="game-grid-c">
        <div class="game-header-c">
            <!-- icon -->
            <svg fill="currentColor" viewBox="0 0 96 96" class="svg-icon-card" style="color: rgb(177, 186, 211) !important;"><!----> <title></title> <g fill-rule="evenodd" clip-rule="evenodd"><path d="M86.68 76.288a48.1 48.1 0 0 0 7.96-17.153 37.16 37.16 0 0 0-15.4 6.118c2.64 3.558 5.12 7.277 7.44 11.035M63.12 93.481c6.84-2.279 12.96-6.037 18.04-10.875-2.48-4.159-5.12-8.237-8-12.115-5.72 6.117-9.44 14.114-10 22.99zm8.72-76.928c0 11.035-3.6 21.231-9.68 29.548 4.28 4.078 8.32 8.356 12.08 12.914a45.15 45.15 0 0 1 21.6-8.036c.08-1 .16-1.96.16-2.999 0-18.312-10.28-34.226-25.36-42.302.76 3.518 1.2 7.157 1.2 10.875m-58.32-1.879C29.2 21.03 43.64 29.828 56.24 40.703c4.8-6.837 7.6-15.154 7.6-24.15A41.5 41.5 0 0 0 61.16 1.88C56.96.68 52.56 0 48 0 34.44 0 22.24 5.638 13.52 14.674m8 52.218c-6.76 0-13.16-1.36-19.04-3.758C8.84 82.206 26.8 96 48 96c2.4 0 4.72-.24 7.04-.56.16-12.155 5.12-23.19 13.12-31.267-3.48-4.198-7.2-8.156-11.12-11.915-9.12 9.076-21.64 14.674-35.48 14.674z"></path><path d="M51.08 46.82A145.9 145.9 0 0 0 8.24 21.152C3.04 28.788 0 38.024 0 47.98c0 1.72.12 3.439.28 5.118 6.24 3.638 13.48 5.758 21.24 5.758 11.48 0 21.92-4.599 29.56-12.075z"></path></g><!----></svg>
            <span class="text-white text-semibold text-md flex-1">Trending Sports</span>
            <!-- arrows -->
            <div class="arrows">
                <!-- left -->
                <div class="left-arrow">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon-r" style=""><!----> <title></title> <path d="M56 37.486H25.091L35.335 47.73l-6.313 6.314L8 33.022 29.022 12l6.313 6.314-10.244 10.244H56v8.933z"></path><!----></svg>
                </div>
                <!-- right -->
                <div class="right-arrow">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon-r" style=""><!----> <title></title> <path d="M8 37.486h30.909L28.665 47.73l6.313 6.314L56 33.022 34.978 12l-6.313 6.314 10.244 10.244H8v8.933z"></path><!----></svg>
                </div>
            </div>
        </div>
        <!-- game grid -->
        <div class="games-grid">
            <div class="one-game-c" v-for="(game, i) in games">
                <!-- image container -->
                <div class="one-game-image">
                    <!-- number container -->
                    <div class="number-container-game">
                        <span class="text-bold text-white f-t-16">{{ i + 1 }}</span>
                    </div>
                    <!-- image -->
                    <img class="game-image" :src="game.gameImg">
                </div>
                <!-- details -->
                <div class="game-details">
                    <!-- circle -->
                    <div class="game-green-circle"></div>
                    <!-- number -->
                    <span class="text-xs">
                        <!-- number -->
                        <span class="text-semibold text-white leading-5">{{ game.playing }} <span class="text-semibold text-grey">playing</span></span>
                    </span>
                </div>
            </div>
        </div>
    </div>
</template>