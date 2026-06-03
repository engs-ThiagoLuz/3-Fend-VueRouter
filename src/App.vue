<script setup></script>

<template>
  <main>
    <nav>
      <RouterLink to="/"> Home </RouterLink>
       |
      <RouterLink to="/usuarios"> Usuarios </RouterLink>
    </nav>

    <RouterView />
  </main>
</template>

<style scoped></style>
