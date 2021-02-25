# **Passos para utilizar a API**
* Baixar o repositório.
* Configurar o ambiente Spring.
* Executar a aplicação.

### Para inserir clientes
> `POST (localhost:8080/clientes) no formato JSON, exemplo:`
> `{`
>     `"nome": "joao"`
> `}`

### Para listar clientes
> `GET (localhost:8080/clientes).`

### Para deletar clientes
> `DELETE (localhost:8080/clientes/id) no formato JSON, exemplo:`
> `{`
>     `"id": "1"`
> `}`

### Para atualizar clientes
> `PUT (localhost:8080/clientes) no formato JSON, exemplo:`
> `{`
>     `"id": "1",`
>     `"nome": "Juliano"`
> `}`

### Para buscar um único cliente
> `GET (localhost:8080/clientes/id)`
