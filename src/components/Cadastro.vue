<script>
</script>
<template>
  <div class="cadastro-container">
    <h2>Componente de Cadastro</h2>
    <form>
      <div>
        <label>Nome Completo:</label>
        <input type="text"/>
      </div>
      <div>
        <label>Email:</label>
        <input type="email"/>
      </div>
      <div>
        <label>Telefone:</label>
        <input type="text"/>
      </div>
      <div>
        <label>CPF:</label>
        <input type="text"/>
      </div>
      <div>
        <label>Endereço:</label>
        <input type="text"/>
      </div>
      <button type="submit">Cadastrar</button>
    </form>
  </div>
</template>

<style scoped>
form{
  margin-top: 1rem;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;

}
form label{
  display: block;
  margin-bottom: .2rem;
}

form input{
  box-sizing: border-box;
  padding: .5rem;
  width: 30%;

}

button{
  padding: .5rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 8px;
  max-width: 200px;
  
}
</style>