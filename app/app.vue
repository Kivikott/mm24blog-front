<script setup>
const items = ref([
  { label: 'home', icon: 'pi pi-home', route: '/' },
  { label: 'cats', icon: 'pi pi-heart', route: '/cats' },
  {
    label: 'kittens',
    icon: 'pi pi-star',
    items: [
      { label: 'all kittens', route: '/kittens' },
      { label: 'Nuustik', route: '/kittens/nuustik' },
      { label: 'any cat name', route: '/kittens/anycatnamehere' },
    ],
  },
]);
</script>

<template>
  <div>
    <Menubar :model="items">
      <template #item="{ item, props, hasSubmenu }">
        <NuxtLink v-if="item.route" v-slot="{ href, navigate }" :to="item.route" custom>
          <a :href="href" v-bind="props.action" @click="navigate">
            <span :class="item.icon" />
            <span>{{ item.label }}</span>
          </a>
        </NuxtLink>
        <a v-else v-bind="props.action">
          <span :class="item.icon" />
          <span>{{ item.label }}</span>
          <span v-if="hasSubmenu" class="pi pi-angle-down" />
        </a>
      </template>
    </Menubar>
    <NuxtRouteAnnouncer />
    <NuxtPage />
  </div>
</template>
