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
            <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon-card" style="color: rgb(177, 186, 211) !important;"><!----> <title></title> <path d="M12.265 47.728.21 14.605a3.574 3.574 0 0 1 2.108-4.552l.024-.008L21.624 3.03a3.55 3.55 0 0 1 4.553 2.082l.008.024.694 1.92L12.69 46.075a9 9 0 0 0-.418 1.598zM63.79 15.513 48.002 58.931a3.53 3.53 0 0 1-4.558 2.1l.024.009-21.948-8.001a3.58 3.58 0 0 1-2.124-4.585l-.008.024 15.787-43.39a3.555 3.555 0 0 1 4.559-2.126l-.024-.008 21.948 8a3.58 3.58 0 0 1 2.124 4.585l.008-.024zM50.457 32.687l-1.386-3.254a1.79 1.79 0 0 0-2.333-.956l.012-.005-2.666 1.175a1.787 1.787 0 0 1-2.316-.948l-.004-.012-1.146-2.667a1.764 1.764 0 0 0-2.332-.93l.012-.004-3.28 1.386a1.74 1.74 0 0 0-.929 2.33l-.004-.01 3.92 9.255a1.816 1.816 0 0 0 2.359.928l-.012.005 9.227-3.947a1.736 1.736 0 0 0 .794-2.356l.004.01z"></path><!----></svg>
            <span class="text-white text-semibold text-md flex-1">Trending Games</span>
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

<style>
.leading-5{
    line-height: 1.5;
}
.game-green-circle{
    background-color: rgb(31, 255, 32);
    border-radius: 100%;
    width: 6.5px;
    height: 6.5px;
}
.game-details{
    display: flex;
    align-items: center;
    gap: 0.25rem;
}
.f-t-16{
    font-size: 16px;
    line-height: 120%;
}
.number-container-game{
    background-color: rgb(47, 69, 83);
    position: absolute;
    left: -1px;
    top: 16px;
    width: 26px;
    box-sizing: border-box;
    padding: 0.5rem 0px;
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 2;
    border-top-right-radius: 0.25rem;
    border-bottom-right-radius: 0.25rem;
}
.game-image{
    position: absolute;
    left: 0;
    right: 0;
    top: 0;
    bottom: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
}
.one-game-image{
    position: relative;
    overflow: hidden;
    border-radius: 0.25rem;
    will-change: transform;
    transition: transform 0.3s;
    cursor: pointer;
}
.one-game-image:hover{
    transform: translateY(-10px);
}
.one-game-image::before{
    display: block;
    content: "";
    width: 100%;
    height: 0;
    padding-top: 134.1463414634%;
}
.one-game-c{
    display: flex;
    flex-direction: column;
    gap: 4px;
}
.games-grid{
    box-sizing: border-box;
    padding-top: 12px;
    display: grid;
    grid-template-columns: repeat(8, 1fr);
    gap: 11px;
}
.svg-icon-r{
    width: 14px;
    height: 14px;
    color: rgb(177, 186, 211);
}
.left-arrow{
    border: 1px solid rgb(47, 69, 83);
    height: 37px;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 50px;
    border-radius: 2rem;
    border-top-right-radius: 0;
    border-bottom-right-radius: 0;
}
.right-arrow{
    border: 1px solid rgb(47, 69, 83);
    height: 37px;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 50px;
    border-radius: 2rem;
    border-top-left-radius: 0;
    border-bottom-left-radius: 0;
    border-left: none;
}
.arrows{
    display: flex;
    align-items: center;
}
.svg-icon-card{
    color: rgb(177, 186, 211);
    width: 18px;
    height: 18px;
}
.game-header-c{
    display: flex;
    align-items: center;
    gap: 0.5rem;
}
.game-grid-c{
    box-sizing: border-box;
    margin-top: 24px;
    display: flex;
    flex-direction: column;
}
</style>