<script setup lang="ts">
import { ref, computed, onMounted } from "vue";
import { useRoute, useRouter } from "vue-router";
import {
  CheckCircle2,
  XCircle,
  ChevronLeft,
  ChevronRight,
  Home,
  RotateCcw,
} from "lucide-vue-next";
import { toast } from "vue-sonner";

// Shadcn Components
import { Button } from "@/components/ui/button";
import {
  Card,
  CardContent,
  CardHeader,
  CardTitle,
  CardFooter,
} from "@/components/ui/card";
import { Progress } from "@/components/ui/progress";

const route = useRoute();
const router = useRouter();

const test = ref<any>(null);
const currentIndex = ref(0);
const score = ref(0);
const isFinished = ref(false);

// We store answers in an array to allow "Previous" navigation without losing state
const userAnswers = ref<Record<number, number>>({});

onMounted(() => {
  const allTests = JSON.parse(localStorage.getItem("app_tests") || "[]");
  const foundTest = allTests.find((t: any) => t.id === route.params.id);

  if (!foundTest) {
    toast.error("Test not found");
    router.push("/take-test");
    return;
  }
  test.value = foundTest;
});

const currentQuestion = computed(
  () => test.value?.questions[currentIndex.value],
);
const progress = computed(
  () => ((currentIndex.value + 1) / test.value?.questions.length) * 100,
);

const handleAnswer = (index: number) => {
  // If already answered this specific question, don't allow change (optional logic)
  if (userAnswers.value[currentIndex.value] !== undefined) return;

  userAnswers.value[currentIndex.value] = index;

  if (index === currentQuestion.value.correct_option) {
    score.value++;
  }
};

const nextQuestion = () => {
  if (currentIndex.value < test.value.questions.length - 1) {
    currentIndex.value++;
  } else {
    isFinished.value = true;
  }
};

const prevQuestion = () => {
  if (currentIndex.value > 0) {
    currentIndex.value--;
  }
};

const getOptionClass = (index: number) => {
  const answeredIndex = userAnswers.value[currentIndex.value];
  if (answeredIndex === undefined) return "hover:bg-slate-100 border-slate-200";

  const isCorrect = index === currentQuestion.value.correct_option;
  const isUserSelected = index === answeredIndex;

  if (isCorrect)
    return "bg-green-100 border-green-500 text-green-700 shadow-sm";
  if (isUserSelected && !isCorrect)
    return "bg-red-100 border-red-500 text-red-700 shadow-sm";

  return "opacity-50 border-slate-200";
};
</script>

<template>
  <div class="flex justify-center items-center p-4 min-h-screen">
    <div
      class="container flex flex-col justify-center items-center py-10 max-w-2xl min-h-screen"
    >
      <div v-if="test && !isFinished" class="space-y-6 w-full">
        <div class="space-y-4">
          <div class="flex justify-between items-end">
            <div>
              <h2
                class="text-sm font-bold tracking-wider uppercase text-muted-foreground"
              >
                Question {{ currentIndex + 1 }}
              </h2>
              <p class="text-2xl font-bold">{{ test.name }}</p>
            </div>
            <span
              class="py-1 px-3 font-mono text-sm font-bold rounded-full bg-slate-100"
            >
              Score: {{ score }}
            </span>
          </div>
          <Progress :model-value="progress" class="h-2 transition-all" />
        </div>

        <Card class="flex flex-col border-2 shadow-xl min-h-[450px]">
          <CardHeader>
            <CardTitle class="text-xl leading-relaxed">
              {{ currentQuestion.question }}
            </CardTitle>
          </CardHeader>

          <CardContent class="grid flex-grow gap-3">
            <button
              v-for="(option, index) in currentQuestion.options"
              :key="index"
              @click="handleAnswer(index)"
              :disabled="userAnswers[currentIndex] !== undefined"
              :class="['w-full flex items-center justify-between p-4 rounded-xl border-2 text-left font-medium transition-all duration-200 h-16',
                getOptionClass(index),
              ]"
            >
              <span class="flex gap-3 items-center">
                <span
                  class="flex justify-center items-center w-7 h-7 text-xs bg-white rounded-full border shadow-sm"
                >
                  {{ String.fromCharCode(65 + index) }}
                </span>
                {{ option }}
              </span>

              <template v-if="userAnswers[currentIndex] !== undefined">
                <CheckCircle2
                  v-if="index === currentQuestion.correct_option"
                  class="w-5 h-5 text-green-600"
                />
                <XCircle
                  v-else-if="index === userAnswers[currentIndex]"
                  class="w-5 h-5 text-red-600"
                />
              </template>
            </button>
          </CardContent>

          <CardFooter class="flex gap-4 p-6 mt-auto border-t bg-slate-50/50">
            <Button
              variant="outline"
              class="flex-1 h-12"
              @click="prevQuestion"
              :disabled="currentIndex === 0"
            >
              <ChevronLeft class="mr-2 w-4 h-4" /> Previous
            </Button>

            <Button
              class="flex-1 h-12"
              @click="nextQuestion"
              :disabled="userAnswers[currentIndex] === undefined"
            >
              {{
                currentIndex === test.questions.length - 1 ? "Finish" : "Next"
              }}
              <ChevronRight class="ml-2 w-4 h-4" />
            </Button>
          </CardFooter>
        </Card>
      </div>

      <Card
        v-else-if="isFinished"
        class="p-8 w-full max-w-md text-center border-2 shadow-2xl"
      >
        <CardContent class="pt-6 space-y-6">
          <div class="text-4xl font-black text-primary">
            {{ Math.round((score / test.questions.length) * 100) }}%
          </div>
          <p class="text-muted-foreground">
            You got {{ score }} out of {{ test.questions.length }} correct.
          </p>
          <div class="flex gap-2">
            <Button
              variant="outline"
              class="flex-1"
              @click="router.push('/take-test')"
              >Exit</Button
            >
            <Button class="flex-1" @click="router.go(0)">Retry</Button>
          </div>
        </CardContent>
      </Card>
    </div>
  </div>
</template>
