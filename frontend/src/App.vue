<template>
  <div id="app">
    <header>
      <h1>Meu Portfólio</h1>
      <nav>
        <router-link to="/">Início</router-link>
        <router-link to="/projetos">Projetos</router-link>
        <router-link to="/contato">Contato</router-link>
      </nav>
    </header>
    <main>
      <router-view/>
    </main>
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  color: #2c3e50;
}
</style>