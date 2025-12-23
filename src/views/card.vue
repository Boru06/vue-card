<template>
  <v-card class="mx-auto my-8" max-width="520" elevation="6">
    <v-img
      src=""
      height="200"
      cover
    ></v-img>
    <v-card-title class="text-h6"> {{ name }} ({{ nickname }}) </v-card-title>
  </v-card>
</template>
<script>
export default {
  name: "card",
  data() {
    return {
      name: "Peerawat Jaitaeng",
      nickname: "Ball",
      age: 23,
      university: "Kasetsart University",
      major: "Computer Engineering",
      sport:'sdfsd'
    };
  },
};
</script>

<style>
</style>