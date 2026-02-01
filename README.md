```markdown
# 🎙️ Automação de Tarefas por Voz com Whisper e PyAutoGUI

> Um projeto de automação desktop que utiliza Inteligência Artificial para transcrever comandos de voz e executar tarefas no sistema operacional.

## 📋 Sobre o Projeto

Este projeto consiste em um script Python (desenvolvido em Jupyter Notebook) que captura áudio do microfone, realiza a transcrição utilizando o modelo **Whisper** da OpenAI e executa ações automatizadas no computador através da biblioteca **PyAutoGUI**.

O objetivo é demonstrar como integrar reconhecimento de fala (ASR) com automação de interface gráfica (RPA) para controlar o computador sem o uso de teclado ou mouse.

### 🚀 Funcionalidades

* **Gravação de Áudio:** Captura comandos de voz diretamente do microfone.
* **Transcrição via IA:** Utiliza o modelo Whisper para converter áudio em texto com alta precisão.
* **Execução de Comandos:** Interpreta o texto transcrito e aciona funções específicas do sistema.
    * 🧮 **Calculadora:** Abre a calculadora do Windows ao comando *"Abra a calculadora."*.
    * 🌐 **Navegador:** Abre o Google Chrome ao comando *"Abra o navegador."*.

## 🛠️ Tecnologias Utilizadas

* [Python 3](https://www.python.org/)
* [OpenAI Whisper](https://github.com/openai/whisper) (Reconhecimento de fala)
* [PyAutoGUI](https://pyautogui.readthedocs.io/) (Automação de GUI)
* [SoundDevice](https://python-sounddevice.readthedocs.io/) (Gravação de áudio)
* [Numpy](https://numpy.org/) & [Scipy](https://scipy.org/) (Processamento de dados)

## 📦 Pré-requisitos

Antes de começar, você precisará ter o **Python** instalado em sua máquina. Além disso, é necessário instalar as bibliotecas dependentes do projeto.

### Instalação das Dependências

Execute o seguinte comando no seu terminal para instalar as bibliotecas necessárias:

```bash
pip install sounddevice scipy numpy pyautogui openai-whisper

```

> **Nota:** O Whisper requer que a ferramenta `ffmpeg` esteja instalada no sistema para processamento de áudio.

## 💻 Como Executar

1. Clone este repositório:
```bash
git clone [https://github.com/seu-usuario/nome-do-projeto.git](https://github.com/seu-usuario/nome-do-projeto.git)

```


2. Acesse a pasta do projeto e abra o arquivo `main.ipynb` utilizando o Jupyter Notebook ou VS Code.
3. Execute as células sequencialmente:
* **Gravação:** O sistema gravará o áudio por 5 segundos (configurável).
* **Transcrição:** O modelo processará o áudio e exibirá o texto reconhecido.
* **Automação:** Se o comando for reconhecido, a ação correspondente será executada.



## 🗣️ Comandos de Voz Suportados

Para testar a automação, fale uma das frases abaixo durante a gravação:

| Comando de Voz | Ação Executada |
| --- | --- |
| **"Abra a calculadora."** | Abre a aplicação de calculadora do Windows. |
| **"Abra o navegador."** | Abre o navegador Google Chrome. |

## 🤝 Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir *issues* ou enviar *pull requests* com melhorias, como novos comandos de voz ou suporte a outros sistemas operacionais.

## 📝 Licença

Este projeto está sob a licença MIT.

---

<p align="center">
Desenvolvido por um programador Python em desenvolvimento 🐍
</p>

```

```