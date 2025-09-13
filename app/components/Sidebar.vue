<script setup>
const openMenu = ref(false)
</script>

<template>
    <div class="_sidebar">
        <!-- side bar header section -->
        <div class="sidebar-header">
            <!-- burger-menu -->
            <div class="burger-menu">
                <!-- inner burger container -->
                <div class="burger-inner">
                    <!-- grey three sticks -->
                    <div class="grey-stick"></div>
                    <div class="grey-stick"></div>
                    <div class="grey-stick"></div>
                </div>
            </div>
            <!-- two button container casino/ sports -->
            <div class="sidebar-header-btn-wrapper">
                <!-- casion button -->
                <div class="sidebar-header-btn">
                    <span class="text-sm text-white text-bold">Casino</span>
                </div>
                <!-- sports button -->
                <div class="sidebar-header-btn">
                    <span class="text-sm text-white text-bold">Sports</span>
                </div>
            </div>
        </div>
        <!-- sidebar content -->
        <div class="sidebar-content">
            <!-- inner content -->
            <div class="inner-content">
                <!-- sidebar menu items -->
                <div class="menu-item" @click="openMenu = !openMenu">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
                    <span class="text-sm leading-1 text-white text-semibold flex-1">Promotions</span>
                    <svg :class="{'rot' : openMenu}" xmlns="http://www.w3.org/2000/svg"  width="24"  height="24"  viewBox="0 0 24 24"  fill="none"  stroke="currentColor"  stroke-width="3.5"  stroke-linecap="round"  stroke-linejoin="round"  class="arr-down icon icon-tabler icons-tabler-outline icon-tabler-chevron-down"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M6 9l6 6l6 -6" /></svg>
                </div>
                <!-- open navigation -->
                <div class="inner-navigation" :class="{'open' : openMenu}">
                    <div class="inner-nav-item">
                        <!-- icon -->
                        <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""> <title></title> <path d="m51.14 36.617-26.656 26.66a2.405 2.405 0 0 1-3.418 0L15.52 57.73a6.535 6.535 0 0 0-9.238-9.238L.734 42.996a2.413 2.413 0 0 1 .004-3.469l26.657-26.656zM41.3.016a2.4 2.4 0 0 1 1.708.71l5.496 5.547a6.532 6.532 0 0 0 9.238 9.238l5.547 5.548c.44.435.71 1.04.711 1.707 0 .667-.271 1.275-.71 1.71l-8.85 8.844L30.695 9.574 39.59.727A2.4 2.4 0 0 1 41.3.016"></path><!----></svg>
                        <!-- text -->
                        <span class="text-sm leading-1 text-white text-semibold flex-1">$250K Race</span>
                    </div>
                    <div class="inner-nav-item">
                        <!-- icon -->
                        <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""> <title></title> <path d="m51.14 36.617-26.656 26.66a2.405 2.405 0 0 1-3.418 0L15.52 57.73a6.535 6.535 0 0 0-9.238-9.238L.734 42.996a2.413 2.413 0 0 1 .004-3.469l26.657-26.656zM41.3.016a2.4 2.4 0 0 1 1.708.71l5.496 5.547a6.532 6.532 0 0 0 9.238 9.238l5.547 5.548c.44.435.71 1.04.711 1.707 0 .667-.271 1.275-.71 1.71l-8.85 8.844L30.695 9.574 39.59.727A2.4 2.4 0 0 1 41.3.016"></path><!----></svg>
                        <!-- text -->
                        <span class="text-sm leading-1 text-white text-semibold flex-1">$100K Race</span>
                    </div>
                    <div class="inner-nav-item">
                        <!-- icon -->
                        <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""> <title></title> <path d="m51.14 36.617-26.656 26.66a2.405 2.405 0 0 1-3.418 0L15.52 57.73a6.535 6.535 0 0 0-9.238-9.238L.734 42.996a2.413 2.413 0 0 1 .004-3.469l26.657-26.656zM41.3.016a2.4 2.4 0 0 1 1.708.71l5.496 5.547a6.532 6.532 0 0 0 9.238 9.238l5.547 5.548c.44.435.71 1.04.711 1.707 0 .667-.271 1.275-.71 1.71l-8.85 8.844L30.695 9.574 39.59.727A2.4 2.4 0 0 1 41.3.016"></path><!----></svg>
                        <!-- text -->
                        <span class="text-sm leading-1 text-white text-semibold flex-1">View All</span>
                    </div>
                </div>
                <!-- item -->
                <div class="menu-item">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
                    <span class="text-sm leading-1 text-white text-semibold flex-1">Affiliate</span>
                </div>
                <!-- item -->
                <div class="menu-item">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
                    <span class="text-sm leading-1 text-white text-semibold flex-1">VIP Club</span>
                </div>
                <!-- item -->
                <div class="menu-item">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
                    <span class="text-sm leading-1 text-white text-semibold flex-1">Blog</span>
                </div>
                <!-- item -->
                <div class="menu-item">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
                    <span class="text-sm leading-1 text-white text-semibold flex-1">Form</span>
                </div>
                <!-- spliter -->
                <div class="seperator">
                    <div class="line-split"></div>
                </div>
                <!-- rest of the items -->
                <div class="menu-item">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
                    <span class="text-sm leading-1 text-white text-semibold flex-1">Sponsorship</span>
                    <svg  xmlns="http://www.w3.org/2000/svg"  width="24"  height="24"  viewBox="0 0 24 24"  fill="none"  stroke="currentColor"  stroke-width="3.5"  stroke-linecap="round"  stroke-linejoin="round"  class="icon icon-tabler icons-tabler-outline icon-tabler-chevron-down"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M6 9l6 6l6 -6" /></svg>
                </div>
                <!-- item -->
                <div class="menu-item">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
                    <span class="text-sm leading-1 text-white text-semibold flex-1">Responsable Gambling</span>
                </div>
                <!-- item -->
                <div class="menu-item">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
                    <span class="text-sm leading-1 text-white text-semibold flex-1">Live Support</span>
                </div>
                <!-- item -->
                <div class="menu-item">
                    <svg fill="currentColor" viewBox="0 0 64 64" class="svg-icon " style=""><!----> <title></title> <path d="M28.652 60.5H11.883c-1.85 0-3.347-1.5-3.347-3.348V37.036c-1.85 0-3.348-1.5-3.348-3.348v-6.722c0-1.85 1.5-3.348 3.348-3.348h20.116zm26.812-36.884H35.347V60.5h16.768c1.85 0 3.349-1.5 3.349-3.348V37.036c1.85 0 3.348-1.5 3.348-3.348v-6.722c0-1.85-1.5-3.348-3.348-3.348zM45.417 3.5C38.006 3.5 32 9.508 32 16.918h13.417c1.85 0 3.349-1.5 3.349-3.348V6.848c0-1.85-1.5-3.348-3.349-3.348m-26.836 0c-1.85 0-3.347 1.5-3.347 3.348v6.722c0 1.85 1.5 3.348 3.347 3.348H32C32 9.506 25.99 3.5 18.58 3.5"></path><!----></svg>
                    <span class="text-sm leading-1 text-white text-semibold flex-1">Language: English</span>
                </div>
            </div>
        </div>
    </div>
</template>

<style>
.arr-down{
    color: #b1bad3;
    width: 14px;
    height: 14px;
    transition: transform 0.15s cubic-bezier(.4,0,.2,1)
}
.arr-down.rot{
    transform: rotate(180deg);
}
.inner-nav-item svg{
    color: #b1bad3;
    width: 14px;
    height: 14px;
}
.inner-nav-item{
    box-sizing: border-box;
    padding: 0px 16px;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    border-radius: 0.25rem;
    height: 40px;
    transition: background-color 0.15s cubic-bezier(.4,0,.2,1);
    cursor: pointer;
}
.inner-nav-item:hover{
    background-color: #2f4553;
}
.inner-navigation{
    display: flex;
    flex-direction: column;
    box-sizing: border-box;
    margin-left: 24px;
    border-left: 2px solid rgb(47, 69, 83);
    max-height: 0px;
    overflow: hidden;
    transition: max-height 0.15s cubic-bezier(.4,0,.2,1);
}
.inner-navigation.open{
    max-height: 300px;
}
.line-split{
    width: 100%;
    height: 2px;
    background-color: #2f4553;
}
.seperator{
    box-sizing: border-box;
    padding: 10px 8px;
    display: flex;
    justify-content: center;
    align-items: center;
}
.flex-1{
    flex: 1;
}
.menu-item svg{
    color: #b1bad3;
    width: 14px;
    height: 14px;
}
.menu-item{
    display: flex;
    align-items: center;
    box-sizing: border-box;
    padding: 0px 16px;
    height: 40px;
    gap: 0.5rem;
    transition: background-color 0.15s cubic-bezier(.4,0,.2,1);
    cursor: pointer;
    position: relative;
}
.menu-item:hover{
    background-color: #2f4553;
}
.inner-content{
    display: flex;
    flex-direction: column;
    border-radius: 0.25rem;
    background-color: rgb(26, 44, 56);
}
.sidebar-content{
    box-sizing: border-box;
    padding: 16px;
}
.sidebar-header-btn{
    height: 36px;
    width: 78px;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 0.25rem;
    background-color: rgb(26, 44, 56);
}
.sidebar-header-btn-wrapper{
    display: flex;
    align-items: center;
    flex: 1;
    gap: 0.5rem;
}
.grey-stick{
    height: 3px;
    width: 100%;
    background-color: #b1bad3;
}
.burger-inner{
    width: 16px;
    height: 16px;
    display: flex;
    flex-direction: column;
   justify-content: space-between;
}
.burger-menu{
    height: 100%;
    width: 60px;
    display: flex;
    justify-content: center;
    align-items: center;
}
._sidebar{
    background-color: rgb(15, 33, 46);
    position: fixed;
    left: 0;
    top: 0;
    width: 240px;
    height: 100vh;
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
}
.sidebar-header{
    box-sizing: border-box;
    display: flex;
    align-items: center;
    height: 60px;
    flex-shrink: 0;
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, .2), 0 4px 6px -2px rgba(0, 0, 0, .1);
    padding-right: 16px;
}
</style>