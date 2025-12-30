<template>
  <button>
    <slot class="slot" />
  </button>
</template>

<style scoped>
button {
  cursor: pointer;
  outline: 0;
  color: #fff;
  background-color: #404060;
  border-color: #0d6efd;
  display: inline-block;
  font-weight: 400;
  line-height: 1.5;
  text-align: center;
  border: 1px solid transparent;
  padding: 6px 12px;
  font-size: 16px;
  border-radius: .25rem;
  transition: transform 0.1s ease-in-out;

}

button:hover {
  transform: scale(1.05);
}
</style>
