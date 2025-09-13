<script setup>
const openSearch = ref(false)
</script>

<template>
    <Sidebar />
    <Navbar />
    <div class="main">
        <!-- hero container -->
        <div class="hero">
            <!-- left hero section -->
            <div class="left-hero">
                <!-- top section -->
                <div class="hero-title-container">
                    <span class="text-white text-large text-bold pd-80">World's Largest Online Casino and Sportsbook</span>
                    <!-- button -->
                    <div class="login-btn blue wi-fit">
                        <span class="text-sm leading-1 text-white text-semibold flex-1">Register</span>
                    </div>
                </div>
                <!-- socials container -->
                <div class="social-wrapper">
                    <span class="text-bold text-grey leading-3 text-xs mr-b-2">Or sign up with</span>
                    <!-- media container -->
                    <div class="social-media-container">
                        <!-- one social media container -->
                        <div class="one-media-c">
                            <svg  xmlns="http://www.w3.org/2000/svg"  width="24"  height="24"  viewBox="0 0 24 24"  fill="currentColor"  class="icon icon-tabler icons-tabler-filled icon-tabler-brand-facebook"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M18 2a1 1 0 0 1 .993 .883l.007 .117v4a1 1 0 0 1 -.883 .993l-.117 .007h-3v1h3a1 1 0 0 1 .991 1.131l-.02 .112l-1 4a1 1 0 0 1 -.858 .75l-.113 .007h-2v6a1 1 0 0 1 -.883 .993l-.117 .007h-4a1 1 0 0 1 -.993 -.883l-.007 -.117v-6h-2a1 1 0 0 1 -.993 -.883l-.007 -.117v-4a1 1 0 0 1 .883 -.993l.117 -.007h2v-1a6 6 0 0 1 5.775 -5.996l.225 -.004h3z" /></svg>
                        </div>
                        <!-- Gmail -->
                        <div class="one-media-c">
                            <svg  xmlns="http://www.w3.org/2000/svg"  width="24"  height="24"  viewBox="0 0 24 24"  fill="currentColor"  class="icon icon-tabler icons-tabler-filled icon-tabler-brand-google"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M12 2a9.96 9.96 0 0 1 6.29 2.226a1 1 0 0 1 .04 1.52l-1.51 1.362a1 1 0 0 1 -1.265 .06a6 6 0 1 0 2.103 6.836l.001 -.004h-3.66a1 1 0 0 1 -.992 -.883l-.007 -.117v-2a1 1 0 0 1 1 -1h6.945a1 1 0 0 1 .994 .89c.04 .367 .061 .737 .061 1.11c0 5.523 -4.477 10 -10 10s-10 -4.477 -10 -10s4.477 -10 10 -10z" /></svg>
                        </div>
                        <!--  -->
                        <div class="one-media-c">
                            <svg fill="none" viewBox="0 0 97 96" class="svg-icon " style=""><!----> <title></title> <path fill="#06C755" d="M48.125 96c26.51 0 48-21.49 48-48s-21.49-48-48-48-48 21.49-48 48 21.49 48 48 48"></path><path fill="#fff" d="M80.165 45.23c0-14.334-14.394-26.018-32.04-26.018s-32.04 11.684-32.04 26.018c0 12.888 11.383 23.608 26.8 25.656 1.024.24 2.47.662 2.831 1.566.301.783.24 2.108.12 2.89 0 0-.36 2.29-.481 2.77-.12.784-.663 3.193 2.77 1.748s18.49-10.901 25.174-18.61c4.638-5.12 6.866-10.239 6.866-16.02"></path><path fill="#06C755" d="M69.505 53.48a.603.603 0 0 0 .602-.602V50.59a.603.603 0 0 0-.602-.603h-6.143V47.64h6.143a.603.603 0 0 0 .602-.603v-2.288a.603.603 0 0 0-.602-.602h-6.143v-2.35h6.143a.603.603 0 0 0 .602-.602v-2.288a.603.603 0 0 0-.602-.602h-9.034a.604.604 0 0 0-.602.602v13.972c0 .362.301.602.602.602zm-33.365 0a.603.603 0 0 0 .602-.602V50.59a.603.603 0 0 0-.602-.603h-6.143V38.906a.603.603 0 0 0-.602-.602h-2.289a.604.604 0 0 0-.602.602v13.972c0 .362.301.602.602.602zm5.48-15.176h-2.288a.6.6 0 0 0-.602.602v14.032c0 .333.27.603.602.603h2.289c.332 0 .602-.27.602-.602V38.906a.6.6 0 0 0-.602-.602m15.478 0H54.81a.604.604 0 0 0-.602.602v8.311l-6.384-8.672v-.06h-2.289a.604.604 0 0 0-.602.602v13.972c0 .361.301.602.602.602h2.289a.603.603 0 0 0 .602-.602v-8.311l6.384 8.672.18.181h2.47a.604.604 0 0 0 .602-.602V39.026a.604.604 0 0 0-.602-.602z"></path><!----></svg>
                        </div>
                        <!-- twitch -->
                        <div class="one-media-c">
                            <svg fill="none" viewBox="0 0 96 96" class="svg-icon " style=""><!----> <title></title> <path fill="#fff" d="M82.378 44.593 68.69 58.281H55.002L42.987 70.297V58.28H27.565V6.875h54.813z"></path><path fill="#9146FF" d="M24.156 0 7 17.156v61.688h20.563V96l17.156-17.156h13.688L89.25 48V0zm58.222 44.593L68.69 58.281H55.002L42.987 70.297V58.28H27.565V6.875h54.813z"></path><path fill="#9146FF" d="M72.156 18.89h-6.875v20.563h6.875zm-18.89 0H46.39v20.563h6.875z"></path><!----></svg>
                        </div>
                    </div>
                </div>
            </div>
            <!-- right hero section -->
            <div class="right-hero">
                <!-- one single container casino -->
                <div class="hero-right-container">
                    <!-- image -->
                    <img class="hero-right-image" src="https://mediumrare.imgix.net/stake-casino-home-18-jul-25-en.png?w=700&h=460&fit=min&auto=format" alt="">
                    <!-- details -->
                    <div class="hero-right-text">
                        <!-- icon -->
                        <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M12.265 47.728.21 14.605a3.574 3.574 0 0 1 2.108-4.552l.024-.008L21.624 3.03a3.55 3.55 0 0 1 4.553 2.082l.008.024.694 1.92L12.69 46.075a9 9 0 0 0-.418 1.598zM63.79 15.513 48.002 58.931a3.53 3.53 0 0 1-4.558 2.1l.024.009-21.948-8.001a3.58 3.58 0 0 1-2.124-4.585l-.008.024 15.787-43.39a3.555 3.555 0 0 1 4.559-2.126l-.024-.008 21.948 8a3.58 3.58 0 0 1 2.124 4.585l.008-.024zM50.457 32.687l-1.386-3.254a1.79 1.79 0 0 0-2.333-.956l.012-.005-2.666 1.175a1.787 1.787 0 0 1-2.316-.948l-.004-.012-1.146-2.667a1.764 1.764 0 0 0-2.332-.93l.012-.004-3.28 1.386a1.74 1.74 0 0 0-.929 2.33l-.004-.01 3.92 9.255a1.816 1.816 0 0 0 2.359.928l-.012.005 9.227-3.947a1.736 1.736 0 0 0 .794-2.356l.004.01z"></path><!----></svg>
                        <!-- text -->
                        <span class="text-bold text-white text-sm flex-1">Casino</span>
                        <!-- live users -->
                        <div class="hero-live-users">
                            <!-- circle -->
                            <div class="green-circle"></div>
                            <!-- text -->
                            <span class="text-semibold text-white text-xs">35,725</span>
                        </div>
                    </div>
                </div>
                <!-- Sports -->
                <div class="hero-right-container">
                    <!-- image -->
                    <img class="hero-right-image" src="https://mediumrare.imgix.net/stake-sports-home-18-jul-25-en.png?w=700&h=460&fit=min&auto=format" alt="">
                    <!-- details -->
                    <div class="hero-right-text">
                        <!-- icon -->
                        <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M12.265 47.728.21 14.605a3.574 3.574 0 0 1 2.108-4.552l.024-.008L21.624 3.03a3.55 3.55 0 0 1 4.553 2.082l.008.024.694 1.92L12.69 46.075a9 9 0 0 0-.418 1.598zM63.79 15.513 48.002 58.931a3.53 3.53 0 0 1-4.558 2.1l.024.009-21.948-8.001a3.58 3.58 0 0 1-2.124-4.585l-.008.024 15.787-43.39a3.555 3.555 0 0 1 4.559-2.126l-.024-.008 21.948 8a3.58 3.58 0 0 1 2.124 4.585l.008-.024zM50.457 32.687l-1.386-3.254a1.79 1.79 0 0 0-2.333-.956l.012-.005-2.666 1.175a1.787 1.787 0 0 1-2.316-.948l-.004-.012-1.146-2.667a1.764 1.764 0 0 0-2.332-.93l.012-.004-3.28 1.386a1.74 1.74 0 0 0-.929 2.33l-.004-.01 3.92 9.255a1.816 1.816 0 0 0 2.359.928l-.012.005 9.227-3.947a1.736 1.736 0 0 0 .794-2.356l.004.01z"></path><!----></svg>
                        <!-- text -->
                        <span class="text-bold text-white text-sm flex-1">Sports</span>
                        <!-- live users -->
                        <div class="hero-live-users">
                            <!-- circle -->
                            <div class="green-circle"></div>
                            <!-- text -->
                            <span class="text-semibold text-white text-xs">7,031</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- search container -->
        <div class="search-wrapper">
            <!-- search container -->
            <div class="search-cointainer">
                <!-- close search here -->
                <span class="close-x-c" :class="{'open' : openSearch}" @click="openSearch = false">
                    <svg  xmlns="http://www.w3.org/2000/svg"  width="24"  height="24"  viewBox="0 0 24 24"  fill="none"  stroke="currentColor"  stroke-width="2"  stroke-linecap="round"  stroke-linejoin="round"  class="x-close-svg icon icon-tabler icons-tabler-outline icon-tabler-x"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M18 6l-12 12" /><path d="M6 6l12 12" /></svg>
                </span>
                <!-- casino -->
                <div class="search-inner-c">
                    <span class="text-white text-bold text-sm">Casino</span>
                    <!-- icon arrow down -->
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round" class="icon icon-tabler icons-tabler-outline icon-tabler-chevron-down"><path stroke="none" d="M0 0h24v24H0z" fill="none"></path><path d="M6 9l6 6l6 -6"></path></svg>
                </div>
                <!-- search -->
                <!-- icon -->
                <svg  xmlns="http://www.w3.org/2000/svg"  width="24"  height="24"  viewBox="0 0 24 24"  fill="none"  stroke="currentColor"  stroke-width="2"  stroke-linecap="round"  stroke-linejoin="round"  class="icon icon-tabler icons-tabler-outline icon-tabler-search"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M10 10m-7 0a7 7 0 1 0 14 0a7 7 0 1 0 -14 0" /><path d="M21 21l-6 -6" /></svg>
                <!-- input search -->
                <input type="text" class="input-search text-white text-xs text-semibold" placeholder="Search your game" @click="openSearch = true">
            </div>
        </div>
        <!-- grid games container -->
        <Gamegrid />
        <!-- sports grid container -->
        <Sportgrid />
        <!-- promotions -->
        <Promotions />
    </div>
    <!-- serach overlay -->
    <div class="search-overlay" :class="{'open' : openSearch}" @click="openSearch = false"></div>
</template>

<style>
.x-close-svg{
    width: 16px;
    height: 16px;
    color: #b1bad3;
}
.close-x-c{
    position: absolute;
    right: 8px;
    top: 50%;
    transform: translateY(-50%);
    display: flex;
    justify-content: center;
    align-items: center;
    opacity: 0;
    visibility: hidden;
    transition: all 0.15s cubic-bezier(.4,0,.2,1);
    cursor: pointer;
}
.close-x-c.open{
    opacity: 1;
    visibility: visible;
}
.search-overlay{
    background-color: #1a2e38b3;
    position: fixed;
    z-index: 50;
    width: 100vw;
    height: calc(100vh - 60px);
    top: 60px;
    left: 0;
    opacity: 0;
    visibility: hidden;
    transition: all 0.15s cubic-bezier(.4,0,.2,1)
}
.search-overlay.open{
    opacity: 1;
    visibility: visible;
}
.input-search:focus{
    outline: none;
}
.input-search{
    flex: 1;
    border: none;
    background-color: transparent;
    box-sizing: border-box;
    padding: 0px 8px;
    height: 100%;
}
.search-cointainer svg{
    color: #b1bad3;
    width: 20px;
    height: 20px;
}
.search-inner-c svg{
    color: #b1bad3;
    width: 14px;
    height: 14px;
    margin-top: 2px;
}
.search-inner-c{
    display: flex;
    align-items: center;
    gap: 0.5rem;
    box-sizing: border-box;
    padding-right: 8px;
    margin-right: 16px;
    border-right: 2px solid rgb(47, 69, 83);
    height: 100%;
}
.search-cointainer{
    height: 41px;
    border: 2px solid rgb(47, 69, 83);
    border-radius: 0.25rem;
    display: flex;
    align-items: center;
    box-sizing: border-box;
    padding: 0px 8px;
    background-color: rgb(15, 33, 46);
    position: relative;
    z-index: 70;
}
.search-wrapper{
    margin-top: 24px;
}
.green-circle{
    width: 6px;
    height: 6px;
    border-radius: 100%;
    background-color: #1fff20;
}
.hero-live-users{
    display: flex;
    align-items: center;
    gap: 0.375rem;
}
.hero-right-text svg{
    height: 14px;
    width: 14px;
    color: rgb(177, 186, 211);
}
.hero-right-text{
    height: 42px;
    box-sizing: border-box;
    padding: 0px 16px;
    background-color: #2f4553;
    display: flex;
    gap: 0.5rem;
    align-items: center;
}
.hero-right-image{
    object-fit: cover;
    max-width: 350px;
    max-height: 230px;
    aspect-ratio: 1.5217391304347827;
    width: 100%;
}
.hero-right-container{
    display: flex;
    flex-direction: column;
    border-radius: 0.25rem;
    background: linear-gradient(0deg, transparent 15%, #017aff 15%);
    overflow: hidden;
}
.right-hero{
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.625rem;
}
.mr-b-2{
    margin-bottom: 0.5rem;
}
.one-media-c svg{
    width: 20px;
    height: 20px;
    fill: #fff;
}
.one-media-c{
    height: 44px;
    width: 44px;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 0.25rem;
    background-color: #2f4553;
}
.social-media-container{
    display: flex;
    align-items: center;
    column-gap: 0.5rem;
}
.social-wrapper{
    display: flex;
    flex-direction: column;
}
.wi-fit{
    width: fit-content;
}
.pd-80{
    padding-right: 80px;
    box-sizing: border-box;
}
.hero-title-container{
    display: flex;
    flex-direction: column;
    row-gap: 16px;
}
.left-hero{
    display: flex;
    flex-direction: column;
    row-gap: 2rem;
}
.hero{
    box-sizing: border-box;
    padding: 32px 0px;
    display: grid;
    grid-template-columns: 40% 55%;
    justify-content: space-between;
}
.main{
    box-sizing: border-box;
    width: calc(100vw - 240px);
    margin-left: 240px;
    margin-top: 60px;
    padding: 0px 44.1px;
}
</style>