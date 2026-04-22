# formulario.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Formulário</title>
</head>
<body>

    <h2>Formulário de Cadastro</h2>

    <form>

        <!-- Parte 1: Informações básicas -->
        <h3>Informações básicas</h3>

        <label>Nome completo:</label><br>
        <input type="text" name="nome"><br><br>

        <label>E-mail:</label><br>
        <input type="email" name="email"><br><br>

        <label>Senha:</label><br>
        <input type="password" name="senha"><br><br>

        <!-- Parte 2: Dados pessoais -->
        <h3>Dados pessoais</h3>

        <label>Data de nascimento:</label><br>
        <input type="date" name="data_nascimento"><br><br>

        <label>Idade:</label><br>
        <input type="number" name="idade" min="0" max="120"><br><br>

        <label>Cor favorita:</label><br>
        <input type="color" name="cor"><br><br>

        <!-- Parte 3: Preferências -->
        <h3>Preferências</h3>

        <label>Gênero:</label><br>
        <input type="radio" name="genero" value="masculino"> Masculino<br>
        <input type="radio" name="genero" value="feminino"> Feminino<br>
        <input type="radio" name="genero" value="outro"> Outro<br><br>

        <label>Interesses:</label><br>
        <input type="checkbox" name="interesse" value="esporte"> Esporte<br>
        <input type="checkbox" name="interesse" value="musica"> Música<br>
        <input type="checkbox" name="interesse" value="tecnologia"> Tecnologia<br>
        <input type="checkbox" name="interesse" value="arte"> Arte<br><br>

        <!-- Parte 4: Outros inputs -->
        <h3>Outros</h3>

        <label>Upload de arquivo:</label><br>
        <input type="file" name="arquivo"><br><br>

        <!-- Botão -->
        <input type="submit" value="Enviar">

    </form>

</body>
</html>
</body>
</html>
