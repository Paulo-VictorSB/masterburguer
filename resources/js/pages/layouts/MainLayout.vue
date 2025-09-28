<template>
    <div>
        <HeaderComponent/>
        <HeroSection/>
        <MainNav/>
    </div>
</template>

<script>
import Header from './HeaderLayout.vue'
import HeroSection from '../HeroSection.vue'
import MainNav from '../MainNav.vue'
export default {
    components: {
        HeaderComponent: Header,
        HeroSection,
        MainNav
    }
}
</script>

<style>

</style>
