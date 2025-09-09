<script setup></script>
<template>
    <div>
        <h2>Lista de Clientes Cadastrados</h2>
        <table>
            <thead>
                <th>Nome</th>
                <th>Email</th>
                <th>Telefone</th>
                <th>CPF</th>
                <th>Endereço</th>
            </thead>
            <tbody>
                <thead>
                    <td>Railson Furtado</td>
                    <td>railson@teste.com.br</td>
                    <td>88999579346</td>
                    <td>12345678912</td>
                    <td>Rua carlota Miguel</td>
                    
                </thead>
            </tbody>
        </table>
    </div>
</template>
<style scoped>
table{
border-collapse: collapse;
width: 100%;
margin-bottom: 50px;
}

th,td{
    border: 1px solid #ccc;
    padding: 8px;
    text-align: left;
}


</style>