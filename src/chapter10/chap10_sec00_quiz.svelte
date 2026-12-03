<!--
  ═══════════════════════════════════════════════════════════════════════════════
  chap10_sec00_quiz.svelte  –  Vorkenntnis-Check zu Kapitel 10 (DE/EN)
  ─ Nur Fragen-Daten, Design und Ablauf liegen in shared/Quiz.svelte
  ─ Sprache über URL-Parameter: ?lang=en, sonst Deutsch
  ─ 3 Themen (4 + 4 + 2 Fragen), alle Fragen pro Durchlauf
  ─ KaTeX-CSS vom CDN, damit die Fonts nicht in die HTML-Datei wandern
  ─ Jede Antwort ist ein Objekt { text, why }: why der richtigen Antwort ist
    die Begründung, why einer falschen Antwort erklärt den typischen Fehler.
    Die Rückmeldung setzt shared/Quiz.svelte daraus zusammen. Die Antworten
    werden gemischt, why darf deshalb nie auf eine Position verweisen.
  ═══════════════════════════════════════════════════════════════════════════════
-->

<svelte:head>
  <link rel="stylesheet"
        href="https://cdn.jsdelivr.net/npm/katex@0.16.47/dist/katex.min.css" />
</svelte:head>

<script>
  import katex from 'katex';
  import Quiz from '../shared/Quiz.svelte';

  // ── Sprache ────────────────────────────────────────────────────────────────
  const lang = new URLSearchParams(window.location.search).get('lang') === 'en'
    ? 'en' : 'de';
  document.documentElement.lang = lang;

  // ── Helfer: Formeln und Code ───────────────────────────────────────────────
  const tex   = s => katex.renderToString(s, { throwOnError: false });
  const esc   = s => s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
  const code  = s => `<code>${esc(s)}</code>`;
  const block = s => `<pre><code>${esc(s)}</code></pre>`;

  // ── Deutsche Fassung (Anrede "Sie") ────────────────────────────────────────
  const MA = 'Mathematik', PY = 'Python', PH = 'Physik';

  const poolDe = [
    // ════ Mathematik ════════════════════════════════════════════════════════
    {
      id: 'ma-aenderungsrate', topic: MA,
      text: `Die Temperatur eines Motors steigt gerade mit
             ${tex('\\dot{T} = 0.05\\,\\text{K/s}')}. Um wie viel steigt sie
             ungefähr in der nächsten Minute, wenn die Änderungsrate so lange
             gleich bleibt?`,
      options: [
        { text: tex('3\\,\\text{K}'),
          why: `Die Änderungsrate gibt an, um wie viel Kelvin die Temperatur pro
                Sekunde steigt. In ${tex('60\\,\\text{s}')} sind das
                ${tex('0.05\\,\\text{K/s} \\cdot 60\\,\\text{s} = 3\\,\\text{K}')}.` },
        { text: tex('0.05\\,\\text{K}'),
          why: `Das ist der Anstieg in einer Sekunde. Eine Minute hat aber
                ${tex('60\\,\\text{s}')}.` },
        { text: tex('0.0008\\,\\text{K}'),
          why: `Hier wurde durch ${tex('60')} geteilt statt mit ${tex('60')}
                multipliziert. In einer Minute steigt die Temperatur stärker als
                in einer Sekunde.` },
        { text: tex('1200\\,\\text{K}'),
          why: `Hier wurde die Zeit durch die Änderungsrate geteilt. Der Anstieg
                ist Änderungsrate mal Zeit.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-vorwaerts', topic: MA,
      text: `Ein Fahrzeug meldet jede Sekunde seine Strecke: nach
             ${tex('0\\,\\text{s}')}, ${tex('1\\,\\text{s}')} und
             ${tex('2\\,\\text{s}')} sind es ${tex('0.0\\,\\text{m}')},
             ${tex('1.5\\,\\text{m}')} und ${tex('4.0\\,\\text{m}')}. Was liefert
             der Vorwärtsdifferenzenquotient für die Geschwindigkeit zum
             Zeitpunkt ${tex('t = 1\\,\\text{s}')}?`,
      options: [
        { text: tex('2.5\\,\\text{m/s}'),
          why: `Der Vorwärtsdifferenzenquotient verwendet den Wert zum Zeitpunkt
                ${tex('t = 1\\,\\text{s}')} und den nächsten Wert:
                ${tex('(4.0 - 1.5)\\,\\text{m} / 1\\,\\text{s} = 2.5\\,\\text{m/s}')}.` },
        { text: tex('1.5\\,\\text{m/s}'),
          why: `Das ist der Rückwärtsdifferenzenquotient
                ${tex('(1.5 - 0.0)\\,\\text{m} / 1\\,\\text{s}')}. Er verwendet
                den vorherigen Wert statt des nächsten.` },
        { text: tex('2.0\\,\\text{m/s}'),
          why: `Das ist der zentrale Differenzenquotient
                ${tex('(4.0 - 0.0)\\,\\text{m} / 2\\,\\text{s}')}. Er verwendet
                den vorherigen und den nächsten Wert.` },
        { text: tex('1.25\\,\\text{m/s}'),
          why: `Hier wurde durch ${tex('2\\,\\text{s}')} geteilt. Zwischen zwei
                aufeinanderfolgenden Meldungen liegt aber nur
                ${tex('1\\,\\text{s}')}.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-exponential', topic: MA,
      text: `Ein Bauteil kühlt nach
             ${tex('T(t) = 20 + 25\\,e^{-t/20}')} ab, mit ${tex('T')} in
             ${tex('°\\text{C}')} und ${tex('t')} in Minuten. Welche Temperatur
             hat es nach ${tex('20')} Minuten?`,
      options: [
        { text: tex('29.2\\,°\\text{C}'),
          why: `Mit ${tex('t = 20')} wird der Exponent ${tex('-1')}, und
                ${tex('e^{-1} \\approx 0.37')}. Also gilt
                ${tex('T(20) = 20 + 25\\,e^{-1} \\approx 29.2')}. Es ist noch gut
                ein Drittel des Abstands zu ${tex('20\\,°\\text{C}')} übrig.` },
        { text: tex('35.8\\,°\\text{C}'),
          why: `Das ist ${tex('20 + 25 \\cdot (1 - e^{-1})')}. So sähe eine
                Erwärmung aus. Hier klingt der Abstand zu
                ${tex('20\\,°\\text{C}')} aber mit ${tex('e^{-t/20}')} ab.` },
        { text: tex('32.5\\,°\\text{C}'),
          why: `Das ist die Mitte zwischen ${tex('45')} und ${tex('20')}. Die
                e-Funktion fällt aber nicht gleichmäßig. Nach ${tex('t = 20')}
                ist nur noch ${tex('e^{-1} \\approx 0.37')} des Abstands übrig,
                nicht die Hälfte.` },
        { text: tex('20.0\\,°\\text{C}'),
          why: `Die Funktion nähert sich ${tex('20\\,°\\text{C}')} nur an,
                erreicht den Wert aber nie. Nach ${tex('20')} Minuten ist
                ${tex('25\\,e^{-1}')} noch deutlich größer als null.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-fehlerordnung', topic: MA,
      text: `Die Trapezregel hat die Fehlerordnung ${tex('2')}. Mit der
             Schrittweite ${tex('0.1')} beträgt ihr Fehler ${tex('0.008')}.
             Welchen Fehler erwarten Sie ungefähr mit der Schrittweite
             ${tex('0.05')}?`,
      options: [
        { text: tex('0.002'),
          why: `Bei Fehlerordnung ${tex('2')} ist der Fehler proportional zum
                Quadrat der Schrittweite. Halbe Schrittweite ergibt ein Viertel
                des Fehlers: ${tex('0.008 / 4 = 0.002')}.` },
        { text: tex('0.004'),
          why: `So sähe Fehlerordnung ${tex('1')} aus. Bei Fehlerordnung
                ${tex('2')} sinkt der Fehler mit dem Quadrat der Schrittweite,
                also auf ein Viertel.` },
        { text: tex('0.001'),
          why: `So sähe Fehlerordnung ${tex('3')} aus, ${tex('0.008 / 2^3')}.
                Bei Fehlerordnung ${tex('2')} ist es ${tex('0.008 / 2^2')}.` },
        { text: tex('0.016'),
          why: `Eine kleinere Schrittweite macht das Ergebnis genauer, der Fehler
                wird also kleiner, nicht größer.` },
      ],
      correct: 0,
    },

    // ════ Python ════════════════════════════════════════════════════════════
    {
      id: 'py-funktion-argument', topic: PY,
      text: `Was gibt dieser Code aus? ${block(
`def verdoppeln(x):
    return 2 * x

def anwenden(f, wert):
    return f(wert) + 1

print(anwenden(verdoppeln, 3))`)}`,
      options: [
        { text: code('7'),
          why: `${code('anwenden()')} erhält die Funktion ${code('verdoppeln')}
                selbst und ruft sie als ${code('f(wert)')} mit 3 auf. Das
                ergibt 6, dazu kommt 1.` },
        { text: code('8'),
          why: `Das wäre ${code('f(wert + 1)')}, also erst 1 addieren und dann
                verdoppeln. Der Code verdoppelt zuerst und addiert dann 1.` },
        { text: code('6'),
          why: `Das ist nur ${code('verdoppeln(3)')}. ${code('anwenden()')}
                addiert zum Ergebnis noch 1.` },
        { text: `Fehlermeldung, weil ${code('verdoppeln')} ohne Klammern
                 übergeben wird`,
          why: `Ohne Klammern übergeben wir die Funktion selbst, wie bei
                ${code('zentral()')} in Kapitel 7.2. Aufgerufen wird sie erst in
                ${code('anwenden()')}.` },
      ],
      correct: 0,
    },
    {
      id: 'py-break', topic: PY,
      text: `Was gibt dieser Code aus? ${block(
`werte = np.array([2, 5, 9, 12])
for k in range(len(werte)):
    if werte[k] >= 8:
        print(k)
        break`)}`,
      options: [
        { text: code('2'),
          why: `Der erste Eintrag mit mindestens 8 ist 9 mit dem Index 2. Der
                Code gibt den Index aus, und ${code('break')} beendet die
                Schleife danach.` },
        { text: code('9'),
          why: `Das ist der Eintrag ${code('werte[k]')}. Der Code gibt aber den
                Index ${code('k')} aus.` },
        { text: `${code('2')} und in der nächsten Zeile ${code('3')}`,
          why: `So wäre es ohne ${code('break')}. Mit ${code('break')} endet
                die Schleife beim ersten Treffer.` },
        { text: code('3'),
          why: `Hier wurde ab 1 gezählt. In Python hat der erste Eintrag den
                Index 0, der Eintrag 9 also den Index 2.` },
      ],
      correct: 0,
    },
    {
      id: 'py-schleife-vorgaenger', topic: PY,
      text: `Was gibt dieser Code aus? ${block(
`werte = np.zeros(4)
werte[0] = 1.0
for k in range(3):
    werte[k + 1] = werte[k] * 2
print(werte)`)}`,
      options: [
        { text: code('[1. 2. 4. 8.]'),
          why: `Jeder Schritt berechnet den nächsten Eintrag aus dem aktuellen.
                Die Schleife läuft für ${code('k = 0, 1, 2')} und füllt die
                Einträge mit den Indizes 1, 2 und 3.` },
        { text: code('[1. 2. 4. 0.]'),
          why: `${code('k')} läuft zwar nur bis 2, geschrieben wird aber
                ${code('werte[k + 1]')}, also bis zum Index 3.` },
        { text: code('[2. 4. 8. 16.]'),
          why: `Der erste Eintrag bleibt 1.0. Die Schleife schreibt nur in
                ${code('werte[k + 1]')}, nie in ${code('werte[0]')}.` },
        { text: `Fehlermeldung, weil ${code('k + 1')} über das Ende des Arrays
                 hinausläuft`,
          why: `Das Array hat vier Einträge mit den Indizes 0 bis 3. Der größte
                Index ${code('k + 1')} ist 3, der Zugriff bleibt also im
                Array.` },
      ],
      correct: 0,
    },
    {
      id: 'py-zweidimensional', topic: PY,
      text: `Was gibt dieser Code aus? ${block(
`y = np.array([[10, 20, 30]])
print(y.shape, y[0, -1])`)}`,
      options: [
        { text: code('(1, 3) 30'),
          why: `Die doppelten eckigen Klammern machen ein zweidimensionales
                Array mit einer Zeile und drei Spalten. ${code('y[0, -1]')} ist
                in Zeile 0 der letzte Eintrag.` },
        { text: code('(3,) 30'),
          why: `Das wäre die Form von ${code('np.array([10, 20, 30])')} mit
                einfachen Klammern. Die doppelten Klammern ergeben eine
                Zeile mit drei Spalten.` },
        { text: code('(3, 1) 30'),
          why: `Hier sind Zeilen und Spalten vertauscht. Die Form nennt zuerst
                die Zeilen, dann die Spalten.` },
        { text: code('(1, 3) 10'),
          why: `Der Index ${code('-1')} zählt vom Ende, er wählt also den letzten
                Eintrag 30, nicht den ersten.` },
      ],
      correct: 0,
    },

    // ════ Physik ════════════════════════════════════════════════════════════
    {
      id: 'ph-waerme', topic: PH,
      text: `Ein Motor mit der Wärmekapazität ${tex('12\\,000\\,\\text{J/K}')}
             nimmt ${tex('60\\,\\text{s}')} lang die Verlustleistung
             ${tex('600\\,\\text{W}')} als Wärme auf und gibt keine Wärme ab. Um
             wie viel steigt seine Temperatur?`,
      options: [
        { text: tex('3\\,\\text{K}'),
          why: `Die Wärme ist Leistung mal Zeit,
                ${tex('600\\,\\text{W} \\cdot 60\\,\\text{s} = 36\\,000\\,\\text{J}')}.
                Geteilt durch die Wärmekapazität ergibt das
                ${tex('3\\,\\text{K}')}.` },
        { text: tex('0.05\\,\\text{K}'),
          why: `Das ist ${tex('600 / 12\\,000')}, also der Anstieg in einer
                Sekunde. Der Motor nimmt die Leistung aber
                ${tex('60\\,\\text{s}')} lang auf.` },
        { text: tex('20\\,\\text{K}'),
          why: `Hier wurde die Wärmekapazität durch die Leistung geteilt. Die
                Temperaturänderung ist Wärme geteilt durch Wärmekapazität.` },
        { text: tex('0.33\\,\\text{K}'),
          why: `Hier wurde die Wärmekapazität durch die Wärme geteilt. Richtig
                ist umgekehrt Wärme geteilt durch Wärmekapazität.` },
      ],
      correct: 0,
    },
    {
      id: 'ph-newton', topic: PH,
      text: `Ein Karton mit ${tex('2\\,\\text{kg}')} fällt nach unten. In diesem
             Moment bremst ihn der Luftwiderstand mit ${tex('12\\,\\text{N}')}.
             Wie groß ist seine Beschleunigung? Rechnen Sie mit
             ${tex('g = 9.81\\,\\text{m/s}^2')}.`,
      options: [
        { text: tex('3.81\\,\\text{m/s}^2'),
          why: `Die Gewichtskraft ${tex('2 \\cdot 9.81\\,\\text{N} = 19.62\\,\\text{N}')}
                zieht nach unten, der Luftwiderstand bremst. Aus
                ${tex('m\\,a = 19.62\\,\\text{N} - 12\\,\\text{N}')} folgt
                ${tex('a = 7.62 / 2\\,\\text{m/s}^2 = 3.81\\,\\text{m/s}^2')}.` },
        { text: tex('9.81\\,\\text{m/s}^2'),
          why: `Das ist der freie Fall ohne Luftwiderstand. Der Luftwiderstand
                bremst den Karton aber.` },
        { text: tex('6.00\\,\\text{m/s}^2'),
          why: `Hier wurde nur der Luftwiderstand durch die Masse geteilt. Auf
                den Karton wirkt aber auch die Gewichtskraft.` },
        { text: tex('15.81\\,\\text{m/s}^2'),
          why: `Hier wurden beide Kräfte addiert. Der Luftwiderstand wirkt aber
                der Gewichtskraft entgegen und zählt deshalb negativ.` },
      ],
      correct: 0,
    },
  ];

  // ── Englische Fassung ──────────────────────────────────────────────────────
  const MA_EN = 'Mathematics', PY_EN = 'Python', PH_EN = 'Physics';

  const poolEn = [
    // ════ Mathematics ═══════════════════════════════════════════════════════
    {
      id: 'ma-aenderungsrate', topic: MA_EN,
      text: `The temperature of a motor is currently rising at
             ${tex('\\dot{T} = 0.05\\,\\text{K/s}')}. By about how much does it
             rise in the next minute if the rate of change stays the same?`,
      options: [
        { text: tex('3\\,\\text{K}'),
          why: `The rate of change says by how many kelvins the temperature rises
                per second. In ${tex('60\\,\\text{s}')} this gives
                ${tex('0.05\\,\\text{K/s} \\cdot 60\\,\\text{s} = 3\\,\\text{K}')}.` },
        { text: tex('0.05\\,\\text{K}'),
          why: `This is the rise in one second. But a minute has
                ${tex('60\\,\\text{s}')}.` },
        { text: tex('0.0008\\,\\text{K}'),
          why: `This divides by ${tex('60')} instead of multiplying by
                ${tex('60')}. In one minute the temperature rises more than in
                one second.` },
        { text: tex('1200\\,\\text{K}'),
          why: `This divides the time by the rate of change. The rise is rate of
                change times time.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-vorwaerts', topic: MA_EN,
      text: `A vehicle reports its distance every second: after
             ${tex('0\\,\\text{s}')}, ${tex('1\\,\\text{s}')} and
             ${tex('2\\,\\text{s}')} it is ${tex('0.0\\,\\text{m}')},
             ${tex('1.5\\,\\text{m}')} and ${tex('4.0\\,\\text{m}')}. What does
             the forward difference quotient give for the speed at
             ${tex('t = 1\\,\\text{s}')}?`,
      options: [
        { text: tex('2.5\\,\\text{m/s}'),
          why: `The forward difference quotient uses the value at
                ${tex('t = 1\\,\\text{s}')} and the next value:
                ${tex('(4.0 - 1.5)\\,\\text{m} / 1\\,\\text{s} = 2.5\\,\\text{m/s}')}.` },
        { text: tex('1.5\\,\\text{m/s}'),
          why: `This is the backward difference quotient
                ${tex('(1.5 - 0.0)\\,\\text{m} / 1\\,\\text{s}')}. It uses the
                previous value instead of the next one.` },
        { text: tex('2.0\\,\\text{m/s}'),
          why: `This is the central difference quotient
                ${tex('(4.0 - 0.0)\\,\\text{m} / 2\\,\\text{s}')}. It uses the
                previous and the next value.` },
        { text: tex('1.25\\,\\text{m/s}'),
          why: `This divides by ${tex('2\\,\\text{s}')}. But only
                ${tex('1\\,\\text{s}')} lies between two consecutive
                reports.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-exponential', topic: MA_EN,
      text: `A component cools down according to
             ${tex('T(t) = 20 + 25\\,e^{-t/20}')}, with ${tex('T')} in
             ${tex('°\\text{C}')} and ${tex('t')} in minutes. What is its
             temperature after ${tex('20')} minutes?`,
      options: [
        { text: tex('29.2\\,°\\text{C}'),
          why: `With ${tex('t = 20')} the exponent becomes ${tex('-1')}, and
                ${tex('e^{-1} \\approx 0.37')}. Hence
                ${tex('T(20) = 20 + 25\\,e^{-1} \\approx 29.2')}. A good third of
                the distance to ${tex('20\\,°\\text{C}')} is still left.` },
        { text: tex('35.8\\,°\\text{C}'),
          why: `This is ${tex('20 + 25 \\cdot (1 - e^{-1})')}, which would
                describe heating up. Here, however, the distance to
                ${tex('20\\,°\\text{C}')} decays with ${tex('e^{-t/20}')}.` },
        { text: tex('32.5\\,°\\text{C}'),
          why: `This is halfway between ${tex('45')} and ${tex('20')}. But the
                exponential function does not fall evenly. After
                ${tex('t = 20')} only ${tex('e^{-1} \\approx 0.37')} of the
                distance is left, not half of it.` },
        { text: tex('20.0\\,°\\text{C}'),
          why: `The function only approaches ${tex('20\\,°\\text{C}')} and never
                reaches it. After ${tex('20')} minutes, ${tex('25\\,e^{-1}')} is
                still clearly greater than zero.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-fehlerordnung', topic: MA_EN,
      text: `The trapezoidal rule has order of accuracy ${tex('2')}. With step
             size ${tex('0.1')} its error is ${tex('0.008')}. What error do you
             expect with step size ${tex('0.05')}?`,
      options: [
        { text: tex('0.002'),
          why: `With order ${tex('2')} the error is proportional to the square of
                the step size. Half the step size gives a quarter of the error:
                ${tex('0.008 / 4 = 0.002')}.` },
        { text: tex('0.004'),
          why: `This would be order ${tex('1')}. With order ${tex('2')} the
                error falls with the square of the step size, i.e. to a
                quarter.` },
        { text: tex('0.001'),
          why: `This would be order ${tex('3')}, ${tex('0.008 / 2^3')}. With
                order ${tex('2')} it is ${tex('0.008 / 2^2')}.` },
        { text: tex('0.016'),
          why: `A smaller step size makes the result more accurate, so the error
                gets smaller, not larger.` },
      ],
      correct: 0,
    },

    // ════ Python ════════════════════════════════════════════════════════════
    {
      id: 'py-funktion-argument', topic: PY_EN,
      text: `What does this code print? ${block(
`def double(x):
    return 2 * x

def apply(f, value):
    return f(value) + 1

print(apply(double, 3))`)}`,
      options: [
        { text: code('7'),
          why: `${code('apply()')} receives the function ${code('double')}
                itself and calls it as ${code('f(value)')} with 3. This gives 6,
                plus 1.` },
        { text: code('8'),
          why: `This would be ${code('f(value + 1)')}, i.e. first add 1, then
                double. The code doubles first and then adds 1.` },
        { text: code('6'),
          why: `This is only ${code('double(3)')}. ${code('apply()')} adds 1 to
                the result.` },
        { text: `an error, because ${code('double')} is passed without
                 parentheses`,
          why: `Without parentheses we pass the function itself, as with
                ${code('central()')} in Chapter 7.2. It is only called inside
                ${code('apply()')}.` },
      ],
      correct: 0,
    },
    {
      id: 'py-break', topic: PY_EN,
      text: `What does this code print? ${block(
`values = np.array([2, 5, 9, 12])
for k in range(len(values)):
    if values[k] >= 8:
        print(k)
        break`)}`,
      options: [
        { text: code('2'),
          why: `The first entry of at least 8 is 9, at index 2. The code prints
                the index, and ${code('break')} ends the loop afterwards.` },
        { text: code('9'),
          why: `This is the entry ${code('values[k]')}. But the code prints the
                index ${code('k')}.` },
        { text: `${code('2')} and on the next line ${code('3')}`,
          why: `This would happen without ${code('break')}. With
                ${code('break')} the loop ends at the first match.` },
        { text: code('3'),
          why: `This counts from 1. In Python the first entry has index 0, so
                the entry 9 has index 2.` },
      ],
      correct: 0,
    },
    {
      id: 'py-schleife-vorgaenger', topic: PY_EN,
      text: `What does this code print? ${block(
`values = np.zeros(4)
values[0] = 1.0
for k in range(3):
    values[k + 1] = values[k] * 2
print(values)`)}`,
      options: [
        { text: code('[1. 2. 4. 8.]'),
          why: `Each step computes the next entry from the current one. The loop
                runs for ${code('k = 0, 1, 2')} and fills the entries with
                indices 1, 2 and 3.` },
        { text: code('[1. 2. 4. 0.]'),
          why: `${code('k')} only runs up to 2, but the code writes
                ${code('values[k + 1]')}, i.e. up to index 3.` },
        { text: code('[2. 4. 8. 16.]'),
          why: `The first entry stays 1.0. The loop only writes to
                ${code('values[k + 1]')}, never to ${code('values[0]')}.` },
        { text: `an error, because ${code('k + 1')} runs past the end of the
                 array`,
          why: `The array has four entries with indices 0 to 3. The largest
                index ${code('k + 1')} is 3, so the access stays inside the
                array.` },
      ],
      correct: 0,
    },
    {
      id: 'py-zweidimensional', topic: PY_EN,
      text: `What does this code print? ${block(
`y = np.array([[10, 20, 30]])
print(y.shape, y[0, -1])`)}`,
      options: [
        { text: code('(1, 3) 30'),
          why: `The double square brackets create a two-dimensional array with
                one row and three columns. ${code('y[0, -1]')} is the last entry
                in row 0.` },
        { text: code('(3,) 30'),
          why: `This would be the shape of ${code('np.array([10, 20, 30])')}
                with single brackets. The double brackets give one row with
                three columns.` },
        { text: code('(3, 1) 30'),
          why: `Rows and columns are swapped. The shape names the rows first,
                then the columns.` },
        { text: code('(1, 3) 10'),
          why: `The index ${code('-1')} counts from the end, so it selects the
                last entry 30, not the first.` },
      ],
      correct: 0,
    },

    // ════ Physics ═══════════════════════════════════════════════════════════
    {
      id: 'ph-waerme', topic: PH_EN,
      text: `A motor with a heat capacity of ${tex('12\\,000\\,\\text{J/K}')}
             takes up a power loss of ${tex('600\\,\\text{W}')} as heat for
             ${tex('60\\,\\text{s}')} and does not release any heat. By how much
             does its temperature rise?`,
      options: [
        { text: tex('3\\,\\text{K}'),
          why: `The heat is power times time,
                ${tex('600\\,\\text{W} \\cdot 60\\,\\text{s} = 36\\,000\\,\\text{J}')}.
                Divided by the heat capacity this gives
                ${tex('3\\,\\text{K}')}.` },
        { text: tex('0.05\\,\\text{K}'),
          why: `This is ${tex('600 / 12\\,000')}, i.e. the rise in one second.
                But the motor takes up the power for ${tex('60\\,\\text{s}')}.` },
        { text: tex('20\\,\\text{K}'),
          why: `This divides the heat capacity by the power. The temperature
                change is heat divided by heat capacity.` },
        { text: tex('0.33\\,\\text{K}'),
          why: `This divides the heat capacity by the heat. It is the other way
                round: heat divided by heat capacity.` },
      ],
      correct: 0,
    },
    {
      id: 'ph-newton', topic: PH_EN,
      text: `A box of ${tex('2\\,\\text{kg}')} is falling. At this moment, air
             resistance slows it down with ${tex('12\\,\\text{N}')}. What is its
             acceleration? Use ${tex('g = 9.81\\,\\text{m/s}^2')}.`,
      options: [
        { text: tex('3.81\\,\\text{m/s}^2'),
          why: `The weight ${tex('2 \\cdot 9.81\\,\\text{N} = 19.62\\,\\text{N}')}
                pulls downwards, air resistance slows the box down. From
                ${tex('m\\,a = 19.62\\,\\text{N} - 12\\,\\text{N}')} we get
                ${tex('a = 7.62 / 2\\,\\text{m/s}^2 = 3.81\\,\\text{m/s}^2')}.` },
        { text: tex('9.81\\,\\text{m/s}^2'),
          why: `This is free fall without air resistance. But air resistance
                slows the box down.` },
        { text: tex('6.00\\,\\text{m/s}^2'),
          why: `This only divides the air resistance by the mass. But the weight
                also acts on the box.` },
        { text: tex('15.81\\,\\text{m/s}^2'),
          why: `This adds both forces. But air resistance acts against the
                weight and therefore counts negative.` },
      ],
      correct: 0,
    },
  ];

  // ── Texte der Auswertung ───────────────────────────────────────────────────
  const SETTINGS = {
    de: {
      title: 'Vorkenntnis-Check zu Kapitel 10',
      pool: poolDe,
      messages: {
        perfect: 'Alles richtig. Sie sind gut auf Kapitel 10 vorbereitet.',
        good: 'Gut vorbereitet! Was Sie zu den Themen mit Fehlern wiederholen können, steht unter dem Quiz.',
        weak: 'Wiederholen Sie die Themen mit Fehlern mit den Hinweisen unter dem Quiz. Beim nächsten Durchlauf kommen die falsch beantworteten Fragen zuerst.',
      },
    },
    en: {
      title: 'Prerequisite check for Chapter 10',
      pool: poolEn,
      messages: {
        perfect: 'All correct. You are well prepared for Chapter 10.',
        good: 'Well prepared! What to review for the topics with mistakes is listed below the quiz.',
        weak: 'Review the topics with mistakes using the notes below the quiz. In the next round, the questions you got wrong come first.',
      },
    },
  };
  const S = SETTINGS[lang];
</script>

<Quiz title={S.title} pool={S.pool} nShow={S.pool.length} {lang}
      messages={S.messages} storageKey={`anm-chap10-sec00-${lang}`} />
