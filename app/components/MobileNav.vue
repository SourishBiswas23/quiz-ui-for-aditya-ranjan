<script setup lang="ts">
import { Menu } from "lucide-vue-next";

const navItems = [
  { name: "Home", href: "/" },
  { name: "Create Test", href: "/create-test" },
  { name: "Take Test", href: "/take-test" },
  { name: "Result", href: "/result" },
];

const isOpen = ref(false);
const route = useRoute();
watch(
  () => route.fullPath,
  () => {
    isOpen.value = false;
  },
);
</script>

<template>
  <Sheet v-model:open="isOpen">
    <SheetTrigger as-child>
      <Button variant="outline" size="icon" class="md:hidden">
        <Menu class="w-5 h-5"></Menu>
        <span class="sr-only">Toggle Menu</span>
      </Button>
    </SheetTrigger>
    <SheetContent side="left" class="w-[300px] sm:w-[400px]">
      <SheetHeader>
        <SheetTitle class="text-left">Navigation</SheetTitle>
      </SheetHeader>
      <nav class="flex flex-col gap-4 mx-4 mt-8">
        <NuxtLink
          v-for="item in navItems"
          :key="item.name"
          :to="item.href"
          class="text-lg font-medium transition-colors hover:text-primary"
        >
          {{ item.name }}
        </NuxtLink>
      </nav>
    </SheetContent>
  </Sheet>
</template>
