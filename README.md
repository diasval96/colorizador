# 🎨 Colorizador

> Uma biblioteca Python simples e em português para dar cor e estilo às mensagens no terminal — incluindo suporte a Termux.

[![PyPI](https://img.shields.io/pypi/v/colorizador.svg)](https://pypi.org/project/colorizador/)
[![Python](https://img.shields.io/pypi/pyversions/colorizador.svg)](https://pypi.org/project/colorizador/)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green.svg)](LICENSE)

## 📌 Status do projeto

**Versão final: 1.0.0** — o projeto está concluído e mantém-se em modo de manutenção.

O desenvolvimento contínuo de novos componentes CLI passou para o projeto **[Estilizador](https://github.com/diasval96/estilizador)**, que oferece uma experiência mais completa para barras de progresso, menus e interfaces visuais.

## ✨ Recursos

- API simples e escrita em português
- Zero dependências externas
- Compatível com Python 3.7 ou superior
- Cores ANSI para texto e fundo
- Cores adicionais de 256 cores
- Atalhos para sucesso, erro, aviso e informação
- Detecta automaticamente se o terminal suporta ANSI
- Respeita a variável de ambiente `NO_COLOR`
- Funciona em terminais comuns e no Termux

## 📦 Instalação

```bash
pip install colorizador
```

Para atualizar uma instalação existente:

```bash
pip install --upgrade colorizador
```

## 🚀 Uso rápido

### Cores diretas

```python
import colorizador

print(f"{colorizador.verde}Operação concluída!{colorizador.reset}")
print(f"{colorizador.fundo_amarelo}{colorizador.preto} Aviso importante {colorizador.reset}")
```

Sempre use `colorizador.reset` ao utilizar variáveis de cor diretamente. Isso evita que a formatação continue ativa em textos ou mensagens posteriores, especialmente em chamadas de `input()`.

### Funções facilitadoras

As funções abaixo adicionam um ícone e restauram a formatação automaticamente:

```python
import colorizador

colorizador.sucesso("Arquivo baixado com sucesso!")
colorizador.erro("Falha ao conectar ao servidor.")
colorizador.aviso("O espaço em disco está acabando.")
colorizador.info("Nova atualização disponível.")
```

Saída esperada em um terminal compatível:

```text
✓ Arquivo baixado com sucesso!
✗ Falha ao conectar ao servidor.
⚠ O espaço em disco está acabando.
ℹ Nova atualização disponível.
```

### Personalização

```python
import colorizador

colorizador.colorir(
    "Mensagem personalizada",
    cor_texto=colorizador.azul_claro,
    cor_fundo=colorizador.fundo_preto,
)
```

A função `colorir()` aceita `cor_texto` e `cor_fundo` como parâmetros opcionais.

## 🎨 Paleta disponível

| Cor de texto | Cor de fundo |
| :--- | :--- |
| `preto` | `fundo_preto` |
| `vermelho` | `fundo_vermelho` |
| `verde` | `fundo_verde` |
| `amarelo` | `fundo_amarelo` |
| `azul` | `fundo_azul` |
| `branco` | `fundo_branco` |
| `azul_claro` | — |
| `rosa` | — |
| `dourado` | — |
| `laranja` | — |

### Controle

| Nome | Função |
| :--- | :--- |
| `reset` | Restaura as cores e estilos padrão |
| `ATIVO` | Indica se os códigos ANSI estão ativos |

As cores são desativadas automaticamente quando a saída não é um terminal, quando `NO_COLOR` está definido ou quando o suporte ANSI não é detectado.

## 🧩 API

| Nome | Uso |
| :--- | :--- |
| `sucesso(texto)` | Mostra uma mensagem verde com `✓` |
| `erro(texto)` | Mostra uma mensagem vermelha com `✗` |
| `aviso(texto)` | Mostra uma mensagem amarela com `⚠` |
| `info(texto)` | Mostra uma mensagem azul clara com `ℹ` |
| `colorir(texto, cor_texto, cor_fundo)` | Exibe texto com cores personalizadas e reset automático |

## 📱 Termux

A biblioteca não requer instalações externas adicionais. Certifique-se apenas de que a saída esteja no terminal do Termux:

```bash
pkg install python
pip install --upgrade pip
pip install colorizador
```

## 🛠️ Desenvolvimento local

Clone o repositório e execute o pacote diretamente:

```bash
git clone https://github.com/diasval96/colorizador.git
cd colorizador
python -m pip install -e .
```

## 🤝 Contribuição

Sugestões de correções e melhorias são bem-vindas. Para mudanças maiores, abra uma issue para discutir a proposta antes de enviar um pull request.

1. Faça um fork do projeto
2. Crie uma branch para sua alteração
3. Envie um pull request com uma descrição clara

## 📄 Licença

Distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais informações.

---

Criado por **Dias Valente 96** · [Perfil no GitHub](https://github.com/diasval96)
