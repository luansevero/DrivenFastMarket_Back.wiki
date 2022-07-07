# 💻 API Documentation

### Login
POST ```/signIn```

```
{
    email: "",
    password: ""
}
```

### SignUp
POST ```/signUp```

```
{
    name: "",
    email: "",
    password: ""
}
```

### Cadastrar Produto
POST ```/registerProduct```

Objeto recebido pelo body do request
```
{
     "nome": "",
     "preco": number,
     "categoria": "",
     "descricao": "",
     "image": "",
     "tipo": ""
}
``` 
### Recuperar todos os Produtos
GET ```/getAllProducts```

### Recuperar todos os produtos por categoria
GET ```/getAllProductsByByCategory/:idCategoria```

O idCategoria é passado pelo parametro da rota, uma string representa o id da categoria. Só aceita categorias que já foram cadastradas.

### Recuperar um produto especifico
GET ```/getProductById/:idCategoria/:nomeProduto```

O idCategoria é passado pelo parametro da rota, uma string representa o id da categoria. Só aceita categorias que já foram cadastradas.
O nome é passado pelo parametro da rota, uma string representa o nome do produto. Só aceita produtos que já foram cadastrados.

### Atualizar Produto
PUT ```/updateProduct/:nomeProduto```

O nome é passado pelo parametro da rota, uma string representa o nome do produto. Só aceita produtos que já foram cadastrados.
O campo a ser atualizado é passado pelo body do request, só aceita um campo por vez.

### Deletar produto
DELETE ```/deleteProduct/:nomeProduto```

O nomeProduto é passado pelo parametro da rota, uma string representa o id do produto. Só aceita produtos que já foram cadastrados.
Necessario autenticar o usuario para deletar um produto.

### Recuperar todos os produtos por Categoria e Tipo
GET ```/getAllProductsByType/:idCategoria/:tipoProduto```

O idCategoria é passado pelo parametro da rota, uma string representa o id da categoria. Só aceita categorias que já foram cadastradas.
O tipo é passado pelo parametro da rota, uma string representa o tipo do produto. Só aceita tipos que já foram cadastrados.

### Recuperar todas as categorias
GET ```/getAllCategories```

### Salvar uma nova categoria e tipo
POST ```/saveCategory```

Necessario autenticacao para cadastrar uma categoria.
Objeto recebido pelo body do request
```
{
    "nome": "",
    "tipo": "",
    "image": ""
}
```

