<script setup>

</script>

<template>
  <div class="wrapper"> 
    <div class="content-wrapper-bg">
      <div class="content">
        
      </div>

    </div>
  </div>
</template>

<style scoped>
.wrapper {
    height: min(100vh);
    background-color: aqua;
    display: flex;
    justify-content: center;
    align-items: center;
}

.content-wrapper-bg{
    width: min(100vw, calc(100vh * 9 / 16));
    aspect-ratio: 9 / 16;
    background-image: url("./assets/bg.png");
    background-position: center;
    background-size: 100% 100%;
}



</style>
