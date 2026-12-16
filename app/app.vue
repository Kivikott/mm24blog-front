<script setup>
import { NConfigProvider, NMenu } from 'naive-ui';
import { NuxtLink } from '#components';

const route = useRoute();

function link(label, to) {
  return {
    key: to,
    label: () => h(NuxtLink, { to }, { default: () => label }),
  };
}

const menuOptions = [
  link('home', '/'),
  link('cats', '/cats'),
  {
    label: 'kittens',
    key: 'kittens',
    children: [
      link('all kittens', '/kittens'),
      link('Nuustik', '/kittens/nuustik'),
      link('any cat name', '/kittens/anycatnamehere'),
    ],
  },
];
</script>

<template>
  <NConfigProvider>
    <NMenu :value="route.path" mode="horizontal" :options="menuOptions" />
    <NuxtRouteAnnouncer />
    <NuxtPage />
  </NConfigProvider>
</template>
