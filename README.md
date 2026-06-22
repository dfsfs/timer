````markdown
# Timer

Relógio de projeção para avaliações, testes, exames e apresentações.

Desenvolvido para ser simples, legível à distância e com o mínimo de distrações possível.

## Funcionalidades

- Hora atual em tempo real
- Data atual
- Tempo restante
- Horário de início e fim
- Mudança de cor:
  - Laranja nos últimos 15 minutos
  - Vermelho nos últimos 5 minutos
- Mensagem de avaliação terminada
- Fullscreen automático ao iniciar
- Wake Lock (quando suportado pelo navegador)
- Guarda automaticamente os últimos horários utilizados

---

## Utilização

### Modo normal

Abrir:

```text
https://dfsfs.github.io/timer
````

Será apresentado um formulário para introduzir:

* Hora de início
* Hora de fim

Depois clicar em **Iniciar**.

---

### Modo direto por URL

Também é possível abrir diretamente com os horários já definidos.

Exemplo:

```text
https://dfsfs.github.io/timer/?inicio=14:00&fim=16:00
```

ou

```text
https://dfsfs.github.io/timer?inicio=14:00&fim=16:00
```

---

## Exemplos

### Avaliação de 2 horas

```text
https://dfsfs.github.io/timer/?inicio=14:00&fim=16:00
```

### Avaliação de 90 minutos

```text
https://dfsfs.github.io/timer/?inicio=09:30&fim=11:00
```

### Avaliação de 3 horas

```text
https://dfsfs.github.io/timer/?inicio=13:00&fim=16:00
```

---

## Atalhos de teclado

| Tecla | Função                    |
| ----- | ------------------------- |
| F     | Entrar/Sair de fullscreen |
| ESC   | Sair de fullscreen        |
| R     | Reconfigurar horários     |

---

## Estrutura do projeto

```text
timer/
│
├── index.html
└── README.md
```

---

## Licença

Utilização livre para fins académicos e educativos.

