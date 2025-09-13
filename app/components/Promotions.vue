<script setup>

</script>

<template>
    <!-- grid -->
    <div class="game-grid-c">
        <div class="game-header-c">
            <!-- icon -->
            <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon-card" style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
            <span class="text-white text-semibold text-md flex-1">Promotions Sports</span>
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
        <!-- promotion grid 3 grid -->
        <div class="promotion-grid">
            <!-- frank -->
            <div class="one-promo-container">
                <!-- left section -->
                <div class="left-promo">
                    <!-- promo white container -->
                    <div class="white-promo-container">
                        <span class="text-xs leading-5 text-black text-semibold">Promotion</span>
                    </div>
                    <!-- title promo -->
                    <span class="text-white text-semibold font-18">Frankie's St Leger Raffle</span>
                    <!-- share -->
                    <span class="text-sm text-grey text-semibold">Share in $40,000</span>
                    <span class="text-sm text-white text-bold">Read More</span>
                </div>
                <!-- right section -->
                <img class="promo-image" src="https://cdn.sanity.io/images/tdrhge4k/stake-com-production/d23c871f7d6dca758b43f93df13837d1482da473-1080x1080.png?w=330&h=330&fit=min&auto=format">
            </div>
            <!-- chicken -->
            <div class="one-promo-container">
                <!-- left section -->
                <div class="left-promo">
                    <!-- promo white container -->
                    <div class="white-promo-container">
                        <span class="text-xs leading-5 text-black text-semibold">Promotion</span>
                    </div>
                    <!-- title promo -->
                    <span class="text-white text-semibold font-18">Frankie's St Leger Raffle</span>
                    <!-- share -->
                    <span class="text-sm text-grey text-semibold">Share in $40,000</span>
                    <span class="text-sm text-white text-bold">Read More</span>
                </div>
                <!-- right section -->
                <img class="promo-image" src="https://cdn.sanity.io/images/tdrhge4k/stake-com-production/49b398d678f8901e0cf6b1c9932e58337764ac20-1080x1080.png?w=330&h=330&fit=min&auto=format">
            </div>
            <!-- euroBasket -->
            <div class="one-promo-container">
                <!-- left section -->
                <div class="left-promo">
                    <!-- promo white container -->
                    <div class="white-promo-container">
                        <span class="text-xs leading-5 text-black text-semibold">Promotion</span>
                    </div>
                    <!-- title promo -->
                    <span class="text-white text-semibold font-18">Frankie's St Leger Raffle</span>
                    <!-- share -->
                    <span class="text-sm text-grey text-semibold">Share in $40,000</span>
                    <span class="text-sm text-white text-bold">Read More</span>
                </div>
                <!-- right section -->
                <img class="promo-image" src="https://cdn.sanity.io/images/tdrhge4k/stake-com-production/3a2cdfe3975f6ff1fd3fff3a9772361a7da96b49-1080x1080.png?w=330&h=330&fit=min&auto=format">
            </div>
        </div>
    </div>
</template>

<style>
.promo-image{
    width: 100%;
    height: 100%;
    aspect-ratio: 1;
    object-fit: cover;
}
.font-18{
    font-size: 18px;
}
.white-promo-container{
    display: flex;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
    background-color: #fff;
    height: 18px;
    padding: 0px 4px;
    border-radius: 0.25rem;
    width: fit-content;
    margin-bottom: 8px;
}
.left-promo{
    display: flex;
    flex-direction: column;
    gap: 0.125rem;
    box-sizing: border-box;
    padding: 16px;
}
.one-promo-container{
    display: grid;
    grid-template-columns: calc(60% - 20px) 40%;
    min-height: 150px;
    background-color: rgb(33, 55, 67);
    height: 100%;
    gap: 1rem;
    border-radius: 0.25rem;
}
.promotion-grid{
    box-sizing: border-box;
    padding-top: 12px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
}
</style>