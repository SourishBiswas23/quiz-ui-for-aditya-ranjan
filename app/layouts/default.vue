<script setup lang="ts">
import "vue-sonner/style.css";
import { Toaster } from "~/components/ui/sonner";
</script>

<template>
  <div>
    <Toaster />
    <header class="flex justify-between items-center p-4 border-b">
      <div class="text-xl font-bold">Quiz App</div>

      <MobileNav />

      <nav class="hidden gap-6 md:flex">
        <Button variant="ghost" as-child>
          <NuxtLink to="/">Home</NuxtLink>
        </Button>
        <Button variant="ghost" as-child>
          <NuxtLink to="/create-test">Create Test</NuxtLink>
        </Button>
        <Button variant="ghost" as-child>
          <NuxtLink to="/take-test">Take Test</NuxtLink>
        </Button>
        <Button variant="ghost" as-child>
          <NuxtLink to="/result">Result</NuxtLink>
        </Button>
      </nav>
    </header>
    <slot />
  </div>
</template>
