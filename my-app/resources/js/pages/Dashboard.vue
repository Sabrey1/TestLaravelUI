<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { dashboard } from '@/routes';
import { type BreadcrumbItem } from '@/types';
import { Head } from '@inertiajs/vue3';
import AreaChart from "@/components/ui/chart-area/AreaChart.vue";
import PlaceholderPattern from '../components/PlaceholderPattern.vue';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Dashboard',
        href: dashboard().url,
    },
];

const chartData = [
  { month: 'Jan', sales: 120, profit: 40, expenses: 70 },
  { month: 'Feb', sales: 150, profit: 60, expenses: 90 },
  { month: 'Mar', sales: 170, profit: 80, expenses: 100 },
  { month: 'Apr', sales: 130, profit: 50, expenses: 85 },
  { month: 'May', sales: 190, profit: 90, expenses: 110 },
  { month: 'Jun', sales: 210, profit: 100, expenses: 120 },
  { month: 'Jul', sales: 230, profit: 110, expenses: 130 },
  { month: 'Aug', sales: 250, profit: 120, expenses: 140 },
  { month: 'Sep', sales: 270, profit: 130, expenses: 150 },
  { month: 'Oct', sales: 300, profit: 150, expenses: 170 },
]

// ✅ Categories to visualize
const categories = ['sales', 'profit', 'expenses']
</script>

<template>
    <Head title="Dashboard" />
 
    <AppLayout :breadcrumbs="breadcrumbs">
        <div
            class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4"
        >
            <div class="grid auto-rows-min gap-4 md:grid-cols-3">
                <div
                    class="relative aspect-video overflow-hidden rounded-xl border border-sidebar-border/70 dark:border-sidebar-border"
                >
                  ss
                </div>
                <div
                    class="relative aspect-video overflow-hidden rounded-xl border border-sidebar-border/70 dark:border-sidebar-border"
                >
                    <PlaceholderPattern />
                </div>
                <div
                    class="relative aspect-video overflow-hidden rounded-xl border border-sidebar-border/70 dark:border-sidebar-border"
                >
                    <PlaceholderPattern />
                </div>
            </div>
            <div
                class="relative min-h-[100vh] flex-1 rounded-xl border border-sidebar-border/70 md:min-h-min dark:border-sidebar-border"
            >
                  <div class="p-4">
    <AreaChart
      :data="chartData"
      :categories="categories"
      index="month"
      :colors="['#4F46E5', '#10B981', '#F59E0B']"
    />
  </div>
            </div>
        </div>
    </AppLayout>
</template>
