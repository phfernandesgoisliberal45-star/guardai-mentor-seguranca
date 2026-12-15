# Fundamentos de Segurança da Informação

## Vulnerabilidade

Uma vulnerabilidade é uma falha em um sistema, aplicação ou processo que pode permitir comportamentos indesejados.

## Ameaça

Uma ameaça representa algo que pode explorar uma vulnerabilidade.

## Risco

Risco é a combinação entre:

- probabilidade;
- impacto.

## Princípios de Segurança

### Confidencialidade

Garantir que apenas pessoas autorizadas tenham acesso.

### Integridade

Garantir que informações não sejam alteradas indevidamente.

### Disponibilidade

Garantir que sistemas continuem funcionando.

## Boas práticas

- manter sistemas atualizados;
- utilizar autenticação forte;
- aplicar menor privilégio;
- monitorar eventos;
- realizar backups;
- corrigir vulnerabilidades conhecidas.

## SQL Injection

SQL Injection é uma vulnerabilidade que acontece quando dados digitados pelo usuário são inseridos diretamente em uma consulta SQL.

Isso permite que uma entrada maliciosa altere o comando executado no banco de dados.

### Por que acontece

- concatenação de strings para montar consultas;
- uso de f-strings ou formatação com dados do usuário;
- ausência de validação das entradas.

### Exemplo vulnerável

    f"SELECT 1 FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"

### Exemplo seguro

    conexao.execute(
        "SELECT 1 FROM usuarios WHERE username = ? LIMIT 1",
        (usuario,),
    )

### Impacto

- acesso indevido a contas;
- vazamento de dados;
- alteração ou exclusão de informações.

### Princípio afetado

Confidencialidade e integridade.

### Prevenção

- usar consultas parametrizadas;
- nunca concatenar entradas do usuário no SQL;
- aplicar menor privilégio no usuário do banco;
- validar entradas.

## Armazenamento de Senhas

Senhas nunca devem ser armazenadas em texto puro.

Se o banco de dados vazar, todas as senhas ficam expostas.

### Hash de senha

Hash é uma transformação de mão única: a partir dele não é possível recuperar a senha original.

No login, o sistema gera o hash da senha digitada e compara com o hash armazenado.

### Salt

Salt é um valor aleatório adicionado à senha antes do hash.

Ele garante que senhas iguais gerem hashes diferentes e dificulta ataques com tabelas pré-calculadas.

### Algoritmos recomendados

- Argon2id: recomendado atualmente pela OWASP;
- bcrypt: amplamente utilizado e seguro.

Esses algoritmos são lentos de propósito, dificultando ataques de força bruta.

### Alg