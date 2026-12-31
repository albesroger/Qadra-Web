<script setup>
import SiteHeader from "./components/SiteHeader.vue";
import HeroSection from "./components/HeroSection.vue";
import MovementTicker from "./components/MovementTicker.vue";
import FeatureSection from "./components/FeatureSection.vue";
import HowItWorksSection from "./components/HowItWorksSection.vue";
import PricingSection from "./components/PricingSection.vue";
import SiteFooter from "./components/SiteFooter.vue";
import ContactSection from "./components/ContactSection.vue";
</script>

<template>
  <SiteHeader />
  <main>
    <HeroSection />
    <MovementTicker />
    <FeatureSection />
    <HowItWorksSection />
    <PricingSection />
    <ContactSection />
    <SiteFooter />
  </main>
</template>
