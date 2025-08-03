<template>
  <div id="app" class="font-sans">
    <!-- Navbar ama link-yada kale -->
    <nav class="bg-gray-800 p-4 text-white flex space-x-4">
      <router-link to="/" class="hover:underline">Home</router-link>
      <router-link to="/about" class="hover:underline">About</router-link>
    </nav>

    <!-- Halkaan ayaa lagu muujinayaa View-ga -->
    <router-view />
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>
