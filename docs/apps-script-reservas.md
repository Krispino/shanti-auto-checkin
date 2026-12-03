# Apps Script: reserva entra na agenda assim que o e-mail chega

Cole o código abaixo no `Código.gs` (junto com o de `apps-script-agenda.md`),
rode `instalarGatilho` uma vez e **republique como nova versão** (Implementar →
Gerenciar implementações → editar → Nova versão). Sem nova versão a mudança não
vale.

## Por que

O apoio local se baseia na agenda para revisar a limpeza do quarto antes da
chegada. Hoje o evento só nasce quando o hóspede envia o formulário, e muitos
só preenchem na hora do check-in. A reserva precisa estar na agenda desde o
momento em que é feita.

## De onde vem a informação

O Innotel (remetente `suporte@taranis.com.br`, para `shantipousada@gmail.com`)
manda e-mail a cada reserva, em dois formatos:

| Origem | Assunto | Observação |
|---|---|---|
| Innotel (reserva direta, Airbnb e Booking.com) | `Motor de reservas\|Agente de IA\|Airbnb\|Booking.com — Nova Reserva — Pendente\|Confirmada — LOCALIZADOR` e `… — Reserva Modificada\|Reserva Cancelada — LOCALIZADOR` | datas `dd/mm/aaaa`, hóspede em "Hóspede" (vem `N/A` quando o canal ainda não passou o nome), quarto em "Tipo de Quarto"; a plataforma sai do início do assunto |
| Airbnb e Booking.com (formato antigo) | `Reservation Update – Airbnb\|Booking.com – REFERÊNCIA / LOCALIZADOR – confirmed\|modified` | datas ISO, hóspede em "Guest Name", quarto em "Room Name" |

Cada reserva costuma gerar dois e-mails (o do Airbnb às vezes vem com o
nome em branco; o que vem sem nome nunca sobrescreve um evento já nomeado).
O evento é identificado
pela referência (tag `reserva` no evento), então o segundo só confirma o
primeiro. Um e-mail `modified` atualiza as datas do mesmo evento. Um status com
"cancel" marca o evento como CANCELADA e deixa cinza; nada é apagado.

## O que o evento mostra

```
Mariana · Suíte Mangaba · Booking.com
```

O evento nasce **sempre cinza**: cinza na agenda quer dizer "reserva feita, o
hóspede ainda não fez o cadastro". Sem configuração de cama (o e-mail não
traz). Quando o hóspede enviar o formulário, o evento é encontrado e
reescrito com o título completo (`Nome · Configuração · Quarto · Plataforma`),
a descrição com os dados do cadastro e **a cor do quarto**. O quarto vindo do
e-mail é mantido quando o cadastro chega sem quarto (cadastros antigos que
marcaram "Não sei"; o formulário não oferece mais essa opção). O mesmo evento
alimenta o preenchimento automático do quarto no formulário — ver
`apps-script-agenda.md`, seção "Quarto preenchido sozinho no cadastro".

Se o hóspede já tiver feito o cadastro antes do e-mail ser lido (o gatilho roda
a cada 5 minutos), o script não cria um segundo evento: ele adota o evento do
formulário para o mesmo quarto e dia de check-in, só marcando a referência.

Reserva com mais de um quarto (o Innotel lista todos em "Tipo de Quarto")
gera um evento para cada um, com a mesma referência. Modificação atualiza todos
(quarto retirado da reserva fica como CANCELADA) e cancelamento cancela todos.
Evento lançado à mão com a linha `Referência: LOCALIZADOR` na descrição é
reconhecido como da reserva.

Quarto que o script não reconhece sai como `QUARTO A CONFIRMAR`, com o nome
original do Innotel na descrição.

Reserva direta `Pendente` (aguardando pagamento) **não entra** na agenda. O
evento só nasce com o e-mail `Confirmada`, que o Innotel manda depois do
pagamento.

## Código

```javascript
var ROTULO_PROCESSADOS = 'processados_reservas';
var REMETENTE_INNOTEL = 'suporte@taranis.com.br';

var QUARTOS_EMAIL = [
  { chave: 'caliandra', rotulo: 'Suíte Caliandra', padrao: /caliandra/i },
  { chave: 'mangaba',   rotulo: 'Suíte Mangaba',   padrao: /mangaba/i },
  { chave: 'seriema',   rotulo: 'Duplex Seriema',  padrao: /seriema/i },
  { chave: 'maytreia',  rotulo: 'Chalé Maytreia',  padrao: /mayt?reia|maitreya/i },
  { chave: 'mantra',    rotulo: 'Chalé Mantra',    padrao: /mantra/i },
  { chave: 'caninde',   rotulo: 'Duplex Caninde',  padrao: /canind/i }
];

function instalarGatilho() {
  ScriptApp.getProjectTriggers().forEach(function (t) {
    if (t.getHandlerFunction() === 'sincronizarReservasInnotel') ScriptApp.deleteTrigger(t);
  });
  ScriptApp.newTrigger('sincronizarReservasInnotel').timeBased().everyMinutes(5).create();
}

function htmlParaLinhas_(html) {
  return String(html)
    .replace(/<style[\s\S]*?<\/style>/gi, '')
    .replace(/<\/(td|th|tr|p|h\d|div|table)>|<br\s*\/?>/gi, '\n')
    .replace(/<[^>]+>/g, ' ')
    .replace(/&nbsp;/g, ' ')
    .replace(/&amp;/g, '&')
    .split('\n')
    .map(function (l) { return l.replace(/\s+/g, ' ').trim(); })
    .filter(String);
}

function campo_(linhas, rotulo) {
  for (var i = 0; i < linhas.length - 1; i++) {
    if (rotulo.test(linhas[i])) return /:$/.test(linhas[i + 1]) ? '' : linhas[i + 1];
  }
  return '';
}

function dataIso_(texto) {
  var iso = /(\d{4})-(\d{2})-(\d{2})/.exec(texto);
  if (iso) return iso[0];
  var br = /(\d{2})\/(\d{2})\/(\d{4})/.exec(texto);
  return br ? br[3] + '-' + br[2] + '-' + br[1] : '';
}

function reconhecerQuarto_(textoQuarto) {
  for (var i = 0; i < QUARTOS_EMAIL.length; i++) {
    if (QUARTOS_EMAIL[i].padrao.test(textoQuarto)) return QUARTOS_EMAIL[i];
  }
  return null;
}

function interpretarEmail_(assunto, html) {
  var linhas = htmlParaLinhas_(html);
  var innotel = /(Airbnb|Booking(?:\.com)?|Agente de IA|Motor de reservas)\s+[—–-]\s+(Nova Reserva|Reserva Modificada|Reserva Cancelada)(?:\s+[—–-]\s+(Pendente|Confirmada|Cancelada))?\s+[—–-]\s+(\S+)/i.exec(assunto);
  var ota = /Reservation Update\s+[—–-]\s+(.+?)\s+[—–-]\s+(\S+)\s*\/\s*(\S+)\s+[—–-]\s+(\w+)/i.exec(assunto);
  var r;

  if (innotel) {
    var tipo = innotel[2] + ' ' + (innotel[3] || '');
    r = {
      referencia: innotel[4],
      plataforma: /airbnb/i.test(innotel[1]) ? 'Airbnb' : /booking/i.test(innotel[1]) ? 'Booking.com' : 'Reserva direta',
      status: /cancel/i.test(tipo) ? 'cancelada' : /pendente/i.test(tipo) ? 'pendente' : /modific/i.test(tipo) ? 'modificada' : 'confirmada',
      nome: campo_(linhas, /^h(&oacute;|ó)spede$/i),
      quartoOriginal: campo_(linhas, /^Tipo de Quarto$/i),
      checkin: dataIso_(campo_(linhas, /^Check-in$/i)),
      checkout: dataIso_(campo_(linhas, /^Check-out$/i)),
      adultos: campo_(linhas, /^Adultos$/i)
    };
  } else if (ota) {
    r = {
      referencia: ota[2],
      plataforma: /booking/i.test(ota[1]) ? 'Booking.com' : /airbnb/i.test(ota[1]) ? 'Airbnb' : ota[1],
      status: /cancel/i.test(ota[4]) ? 'cancelada' : /modif/i.test(ota[4]) ? 'modificada' : 'confirmada',
      nome: campo_(linhas, /^Guest Name:?$/i),
      quartoOriginal: campo_(linhas, /^Room Name:?$/i),
      checkin: dataIso_(campo_(linhas, /^Check-in:?$/i)),
      checkout: dataIso_(campo_(linhas, /^Check-out:?$/i)),
      adultos: ''
    };
    var hospedes = /(\d+)\s*Adults?/i.exec(linhas.join('\n'));
    if (hospedes) r.adultos = hospedes[1];
    if (!r.nome) {
      var lista = /^(.*?)\s*\d+\s*Adults?/i.exec(campo_(linhas, /^Guest\(s\):?$/i));
      if (lista) r.nome = lista[1].trim();
    }
  } else {
    return null;
  }

  if (/^n\/?a$/i.test(r.nome)) r.nome = '';
  if (!r.checkin || !r.checkout) return null;
  r.quartos = reconhecerQuartos_(r.quartoOriginal);
  return r;
}

function reconhecerQuartos_(textoQuarto) {
  return QUARTOS_EMAIL.filter(function (q) { return q.padrao.test(textoQuarto); });
}

function chaveDoEvento_(evento) {
  var quarto = reconhecerQuarto_(evento.getTag('quarto') || evento.getTitle());
  return quarto ? quarto.chave : '';
}

function acharEventosPorReserva_(cal, referencia) {
  var hoje = new Date();
  var de = new Date(hoje.getFullYear(), hoje.getMonth(), hoje.getDate() - 60);
  var ate = new Date(hoje.getFullYear(), hoje.getMonth(), hoje.getDate() + 540);
  var eventos = cal.getEvents(de, ate);
  var marca = 'Referência: ' + referencia;
  return eventos.filter(function (e) {
    var tag = e.getTag('reserva');
    if (tag) return tag === referencia;
    if ((e.getDescription() + '\n').indexOf(marca + '\n') === -1) return false;
    e.setTag('reserva', referencia);
    e.setTag('origem', 'email');
    return true;
  });
}

function tituloReserva_(r) {
  return [
    r.nome.split(' ')[0] || 'Hóspede sem nome',
    r.quarto ? r.quarto.rotulo : 'QUARTO A CONFIRMAR',
    r.plataforma
  ].join(' · ');
}

function descricaoReserva_(r) {
  var linhas = [
    'Hóspede: ' + (r.nome || '—'),
    'Acomodação: ' + (r.quarto ? r.quarto.rotulo : 'NÃO RECONHECIDA — conferir no Innotel'),
    'Nome no Innotel: ' + r.quartoOriginal,
    'Plataforma: ' + r.plataforma,
    'Check-in: ' + r.checkin + '  ·  Check-out: ' + r.checkout
  ];
  if (r.adultos) linhas.push('Adultos: ' + r.adultos);
  linhas.push('Referência: ' + r.referencia);
  linhas.push('');
  linhas.push('Configuração de cama: aguardando o cadastro do hóspede');
  linhas.push('Criado pela reserva em ' + new Date().toLocaleString('pt-BR'));
  return linhas.join('\n');
}

function adotarEventoDoFormulario_(cal, inicio, r) {
  if (!r.quarto) return null;
  var doDia = cal.getEventsForDay(inicio);
  for (var i = 0; i < doDia.length; i++) {
    var e = doDia[i];
    var comecaHoje = e.getAllDayStartDate().getTime() === inicio.getTime();
    if (comecaHoje && e.getTag('origem') === 'formulario' && !e.getTag('reserva') &&
        semAcento_(e.getTitle()).indexOf(semAcento_(r.quarto.rotulo)) !== -1) {
      e.setTag('reserva', r.referencia);
      e.setTag('quarto', r.quarto.chave);
      return e;
    }
  }
  return null;
}

function cancelarEvento_(evento) {
  if (evento.getTitle().indexOf('CANCELADA') === 0) return;
  evento.setTitle('CANCELADA · ' + evento.getTitle());
  evento.setColor(CalendarApp.EventColor.GRAY);
}

function parearEventos_(quartos, eventos) {
  var livres = eventos.slice();
  var pares = quartos.map(function (quarto) {
    var evento = null;
    for (var i = 0; i < livres.length && !evento; i++) {
      if (quarto && chaveDoEvento_(livres[i]) === quarto.chave) evento = livres.splice(i, 1)[0];
    }
    return { quarto: quarto, evento: evento };
  });
  pares.forEach(function (par) {
    if (!par.evento && livres.length) par.evento = livres.shift();
  });
  return { pares: pares, sobras: livres };
}

function aplicarQuarto_(cal, r, inicio, fim, evento) {
  evento = evento || adotarEventoDoFormulario_(cal, inicio, r);

  if (evento) {
    evento.setAllDayDates(inicio, fim);
    if (r.quarto) evento.setTag('quarto', r.quarto.chave);
    if (evento.getTag('origem') === 'email' && r.nome) {
      evento.setTitle(tituloReserva_(r));
      evento.setDescription(descricaoReserva_(r));
    }
    return;
  }

  if (r.status === 'pendente') return;

  evento = cal.createAllDayEvent(tituloReserva_(r), inicio, fim);
  evento.setDescription(descricaoReserva_(r));
  evento.setColor(CalendarApp.EventColor.GRAY);
  evento.setTag('reserva', r.referencia);
  evento.setTag('origem', 'email');
  if (r.quarto) evento.setTag('quarto', r.quarto.chave);
}

function aplicarReserva_(r) {
  var inicio = dataLocal_(r.checkin);
  var checkout = dataLocal_(r.checkout);
  if (!inicio || !checkout || checkout <= inicio) return;
  var fim = new Date(checkout.getFullYear(), checkout.getMonth(), checkout.getDate() + 1);

  var cal = CalendarApp.getCalendarById(AGENDA_ID);
  if (!cal) return;
  var eventos = acharEventosPorReserva_(cal, r.referencia);

  if (r.status === 'cancelada') {
    if (!eventos.length) {
      r.quartos.forEach(function (quarto) {
        r.quarto = quarto;
        var doFormulario = adotarEventoDoFormulario_(cal, inicio, r);
        if (doFormulario) eventos.push(doFormulario);
      });
    }
    eventos.forEach(cancelarEvento_);
    return;
  }

  var resultado = parearEventos_(r.quartos.length ? r.quartos : [null], eventos);
  resultado.pares.forEach(function (par) {
    r.quarto = par.quarto;
    aplicarQuarto_(cal, r, inicio, fim, par.evento);
  });
  if (r.status !== 'pendente' && r.quartos.length) resultado.sobras.forEach(cancelarEvento_);
}

function avisarNaoReconhecido_(assunto) {
  console.warn('E-mail do Innotel não reconhecido: ' + assunto);
  if (!/Nova Reserva|Reserva (Modificada|Cancelada)|Reservation Update/i.test(assunto)) return;
  MailApp.sendEmail(
    'shantipousada@gmail.com',
    'Reserva NÃO entrou na agenda',
    'O script não reconheceu este e-mail do Innotel e a reserva não foi para a agenda.\n' +
    'Lance à mão e avise para ajustar o script.\n\nAssunto: ' + assunto
  );
}

function sincronizarReservasInnotel() {
  var props = PropertiesService.getScriptProperties();
  var vistos = JSON.parse(props.getProperty('reservas_processadas') || '[]');
  var threads = GmailApp.search('from:' + REMETENTE_INNOTEL + ' newer_than:3d').reverse();

  threads.forEach(function (thread) {
    thread.getMessages().forEach(function (msg) {
      var id = msg.getId();
      if (vistos.indexOf(id) !== -1) return;
      try {
        var r = interpretarEmail_(msg.getSubject(), msg.getBody());
        if (r) aplicarReserva_(r);
        else avisarNaoReconhecido_(msg.getSubject());
      } catch (err) {
        console.error('Falha em ' + msg.getSubject() + ': ' + err);
        return;
      }
      vistos.push(id);
    });
  });

  props.setProperty('reservas_processadas', JSON.stringify(vistos.slice(-300)));
}
```

## Mudança em `criarEventoAgenda` (apps-script-agenda.md)

O bloco "Se o hóspede reenviar o formulário…" passa a procurar o evento por
nome **ou**, se o nome não bater (reserva no nome de outra pessoa), por quarto
e data de check-in entre os eventos criados pelo e-mail. Substitua o trecho do
`criarEventoAgenda` a partir de `var quartoInformado` por:

```javascript
function semAcento_(s) {
  return String(s || '').normalize('NFD').replace(/[̀-ͯ]/g, '').toLowerCase();
}

function acharEventoDoCadastro_(cal, inicio, primeiroNome, quartoKey) {
  var doDia = cal.getEventsForDay(inicio);
  var alvo = semAcento_(primeiroNome);
  if (alvo && quartoKey) {
    for (var k = 0; k < doDia.length; k++) {
      if (semAcento_(doDia[k].getTitle()).indexOf(alvo) === 0 && chaveDoEvento_(doDia[k]) === quartoKey) {
        return doDia[k];
      }
    }
  }
  if (alvo) {
    for (var i = 0; i < doDia.length; i++) {
      if (semAcento_(doDia[i].getTitle()).indexOf(alvo) === 0) return doDia[i];
    }
  }
  if (quartoKey) {
    for (var j = 0; j < doDia.length; j++) {
      var comecaHoje = doDia[j].getAllDayStartDate().getTime() === inicio.getTime();
      if (comecaHoje && doDia[j].getTag('origem') === 'email' && doDia[j].getTag('quarto') === quartoKey) {
        return doDia[j];
      }
    }
  }
  return null;
}
```

E, no corpo de `criarEventoAgenda`, depois de calcular `primeiroNome`:

```javascript
  var existente = acharEventoDoCadastro_(cal, inicio, primeiroNome, String(data.quartoKey || '').toLowerCase());
  if (existente && !String(data.quarto || '').trim() && existente.getTag('quarto')) {
    data.quartoKey = existente.getTag('quarto');
    var doEmail = reconhecerQuarto_(data.quartoKey);
    data.quarto = doEmail ? doEmail.rotulo : '';
  }
```

O restante (título, cor, descrição) segue como está, e o ramo final troca o
laço antigo por:

```javascript
  if (existente) {
    existente.setTitle(titulo);
    existente.setDescription(descricaoEvento_(data));
    existente.setColor(cor);
    existente.setTag('origem', 'formulario');
    return;
  }
```

`reconhecerQuarto_` aceita a chave (`mangaba`, `caninde`…) porque cada padrão
casa com o próprio nome da chave.

## Na primeira execução

1. Rodar `instalarGatilho` pelo editor e aceitar as permissões — o script
   passa a ler o Gmail, além de Planilha e Agenda.
2. Rodar `sincronizarReservasInnotel` uma vez à mão e conferir a agenda: os
   e-mails dos últimos 3 dias entram de uma vez.
3. Os eventos antigos do Canindé seguem na cor padrão (azul claro); só os
   novos saem em Mirtilo (azul escuro). Se quiser, recolorir os antigos à mão.
4. E-mail de reserva que o script não reconhece agora chega por aviso em
   `shantipousada@gmail.com` ("Reserva NÃO entrou na agenda"). E-mails de
   pagamento do Innotel são ignorados em silêncio. Atenção: e-mail não
   reconhecido é marcado como visto e não é reprocessado depois que o script
   for corrigido — nesse caso lance o evento à mão.
