<script setup lang="ts">
import { ref, onMounted } from "vue";
import {
  BookOpen,
  Calendar,
  ChevronRight,
  LayoutGrid,
  List,
} from "lucide-vue-next";
import {
  Card,
  CardHeader,
  CardTitle,
  CardDescription,
  CardContent,
  CardFooter,
} from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Badge } from "@/components/ui/badge";

interface Test {
  id: string;
  name: string;
  description: string;
  questions: any[];
  createdAt: string;
  hash: string;
}

const tests = ref<Test[]>([]);

onMounted(() => {
  // Pull from local storage
  const data = localStorage.getItem("app_tests");
  if (data) {
    tests.value = JSON.parse(data);
  }
});

const startTest = (id: string) => {
  // Navigate to the dynamic test route
  navigateTo(`/take-test/${id}`);
};

const formatDate = (dateStr: string) => {
  return new Date(dateStr).toLocaleDateString("en-IN", {
    day: "numeric",
    month: "short",
    year: "numeric",
  });
};
</script>

<template>
  <div class="flex justify-center items-start p-4 min-h-screen bg-slate-50">
    <div class="container py-10 space-y-8">
      <div class="flex justify-between items-center">
        <div>
          <h1 class="text-3xl font-bold tracking-tight">Available Tests</h1>
          <p class="text-muted-foreground">
            Select a challenge to begin your assessment.
          </p>
        </div>
        <Button variant="outline" @click="navigateTo('/create-test')">
          Create New
        </Button>
      </div>

      <div
        v-if="tests.length === 0"
        class="flex flex-col justify-center items-center py-20 rounded-xl border-2 border-dashed"
      >
        <LayoutGrid class="mb-4 w-12 h-12 text-muted-foreground" />
        <h3 class="text-lg font-medium">No tests found</h3>
        <p class="mb-6 text-muted-foreground">
          You haven't uploaded any JSON tests yet.
        </p>
        <Button @click="navigateTo('/create-test')">Go to Create Page</Button>
      </div>

      <div v-else class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
        <Card
          v-for="test in tests"
          :key="test.id"
          class="transition-all duration-300 group hover:border-primary"
        >
          <CardHeader>
            <div class="flex justify-between items-start mb-2">
              <Badge
                variant="secondary"
                class="bg-primary/10 text-primary hover:bg-primary/10"
              >
                {{ test.questions.length }} Questions
              </Badge>
              <span class="font-mono text-[10px] text-muted-foreground">{{
                test.hash.slice(0, 8)
              }}</span>
            </div>
            <CardTitle class="line-clamp-1">{{ test.name }}</CardTitle>
            <CardDescription class="line-clamp-2 min-h-[40px]">
              {{ test.description || "No description provided for this test." }}
            </CardDescription>
          </CardHeader>

          <CardContent>
            <div class="flex gap-4 items-center text-xs text-muted-foreground">
              <div class="flex gap-1 items-center">
                <Calendar class="w-3 h-3" />
                {{ formatDate(test.createdAt) }}
              </div>
            </div>
          </CardContent>

          <CardFooter>
            <Button
              class="w-full group-hover:bg-primary"
              @click="startTest(test.id)"
            >
              Start Test
              <ChevronRight class="ml-2 w-4 h-4" />
            </Button>
          </CardFooter>
        </Card>
      </div>
    </div>
  </div>
</template>
