<script setup lang="ts">
import { ref } from "vue";
import { UploadCloud, CheckCircle2, Save } from "lucide-vue-next";
import { toast } from "vue-sonner";

// Shadcn Components
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import {
  Card,
  CardContent,
  CardDescription,
  CardHeader,
  CardTitle,
  CardFooter,
} from "@/components/ui/card";

const testName = ref("");
const description = ref("");
const uploadedQuestions = ref<any[] | null>(null);
const currentFileHash = ref<string | null>(null);
const fileInput = ref<HTMLInputElement | null>(null);

const validateSchema = (data: any): data is any[] => {
  if (!Array.isArray(data)) return false;

  return data.every((item, index) => {
    const hasQuestion = typeof item.question === "string";
    const hasOptions = Array.isArray(item.options) && item.options.length >= 2;
    // Checking for 'correct_option' based on your provided JSON
    const hasCorrectOption = typeof item.correct_option === "number";

    if (!hasQuestion || !hasOptions || !hasCorrectOption) {
      console.error(`Validation failed at index ${index}`, item);
      return false;
    }
    return true;
  });
};

// Function to generate a SHA-256 hash of the questions array
const generateHash = async (data: any[]): Promise<string> => {
  const msgUint8 = new TextEncoder().encode(JSON.stringify(data));
  const hashBuffer = await crypto.subtle.digest("SHA-256", msgUint8);
  const hashArray = Array.from(new Uint8Array(hashBuffer));
  return hashArray.map((b) => b.toString(16).padStart(2, "0")).join("");
};

const handleFileChange = async (event: Event) => {
  const file = (event.target as HTMLInputElement).files?.[0];
  if (!file) return;

  const reader = new FileReader();
  reader.onload = async (e) => {
    try {
      const json = JSON.parse(e.target?.result as string);
      if (validateSchema(json)) {
        uploadedQuestions.value = json;
        currentFileHash.value = await generateHash(json);
        toast.success(`Validated ${json.length} questions.`);
      } else {
        toast.error(
          "Invalid Format: Each item must have a question, options array, and correct_option index.",
        );
        uploadedQuestions.value = null;
      }
    } catch (err) {
      toast.error("Failed to process JSON.");
    }
  };
  reader.readAsText(file);
};

const saveTest = () => {
  if (
    !testName.value.trim() ||
    !uploadedQuestions.value ||
    !currentFileHash.value
  ) {
    toast.error("Please fill in all fields and upload a file.");
    return;
  }

  const existingTests = JSON.parse(localStorage.getItem("app_tests") || "[]");

  // Efficient Duplicate Check: Compare name OR the content hash
  const isDuplicate = existingTests.some(
    (test: any) =>
      test.name.toLowerCase() === testName.value.toLowerCase() ||
      test.hash === currentFileHash.value,
  );

  if (isDuplicate) {
    toast.warning("A test with this name or content already exists.");
    return;
  }

  const newTest = {
    id: crypto.randomUUID(),
    name: testName.value,
    description: description.value,
    questions: uploadedQuestions.value,
    hash: currentFileHash.value, // Store hash for future comparisons
    createdAt: new Date().toISOString(),
  };

  existingTests.push(newTest);
  localStorage.setItem("app_tests", JSON.stringify(existingTests));

  toast.success("Test saved to local storage!");

  // Reset
  testName.value = "";
  description.value = "";
  uploadedQuestions.value = null;
  currentFileHash.value = null;
};
</script>

<template>
  <div class="flex justify-center items-center p-4 min-h-screen bg-slate-50">
    <Card class="w-full max-w-lg shadow-sm">
      <CardHeader>
        <CardTitle>Create Test</CardTitle>
        <CardDescription
          >Upload JSON to save a new test locally.</CardDescription
        >
      </CardHeader>

      <CardContent class="space-y-6">
        <div class="space-y-2">
          <Label for="test-name">Test Name</Label>
          <Input
            id="test-name"
            v-model="testName"
            placeholder="Enter test title..."
          />
        </div>

        <div class="space-y-2">
          <Label for="description">Add Description</Label>
          <Textarea
            id="description"
            v-model="description"
            placeholder="Optional details..."
          />
        </div>

        <div class="space-y-2">
          <Label>Questions JSON</Label>
          <div
            @click="fileInput?.click()"
            :class="['flex flex-col items-center justify-center rounded-lg border-2 border-dashed p-10 transition-all cursor-pointer',
              currentFileHash
                ? 'border-green-500 bg-green-50'
                : 'border-slate-200 hover:border-primary/50',
            ]"
          >
            <input
              type="file"
              ref="fileInput"
              class="hidden"
              accept=".json"
              @change="handleFileChange"
            />

            <template v-if="!currentFileHash">
              <UploadCloud class="w-8 h-8 text-slate-400" />
              <p class="mt-2 text-sm font-medium text-slate-500">
                Click to upload questions
              </p>
            </template>

            <template v-else>
              <CheckCircle2 class="w-8 h-8 text-green-600" />
              <p class="mt-2 text-sm font-bold text-green-700">
                File Hashed & Ready
              </p>
              <code class="mt-1 text-green-600 opacity-70 text-[10px]"
                >{{ currentFileHash.substring(0, 16) }}...</code
              >
            </template>
          </div>
        </div>
      </CardContent>

      <CardFooter>
        <Button class="w-full" size="lg" @click="saveTest">
          <Save class="mr-2 w-4 h-4" /> Finalize and Save
        </Button>
      </CardFooter>
    </Card>
  </div>
</template>
