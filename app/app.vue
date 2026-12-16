<script setup>
const route = useRoute();
</script>

<template>
  <div>
    <el-menu :default-active="route.path" mode="horizontal" router>
      <el-menu-item index="/">home</el-menu-item>
      <el-menu-item index="/cats">cats</el-menu-item>
      <el-sub-menu index="kittens">
        <template #title>kittens</template>
        <el-menu-item index="/kittens">all kittens</el-menu-item>
        <el-menu-item index="/kittens/nuustik">Nuustik</el-menu-item>
        <el-menu-item index="/kittens/anycatnamehere">any cat name</el-menu-item>
      </el-sub-menu>
    </el-menu>
    <NuxtRouteAnnouncer />
    <NuxtPage />
  </div>
</template>
