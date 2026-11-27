<!--
  ═══════════════════════════════════════════════════════════════════════════════
  chap09_sec00_quiz.svelte  –  Vorkenntnis-Check zu Kapitel 9 (DE/EN)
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
      id: 'ma-stammfunktion', topic: MA,
      text: `Welchen Wert hat das Integral
             ${tex('\\displaystyle\\int_0^2 3x^2\\,\\mathrm{d}x')}?`,
      options: [
        { text: tex('8'),
          why: `Eine Stammfunktion von ${tex('3x^2')} ist ${tex('F(x) = x^3')}.
                Damit gilt ${tex('F(2) - F(0) = 8 - 0 = 8')}.` },
        { text: tex('24'),
          why: `Das ist der Funktionswert ${tex('3 \\cdot 2^2 = 12')} am rechten
                Rand mal die Breite ${tex('2')}, also ein Rechteck. Die Funktion
                steigt aber, das Rechteck ist größer als die Fläche unter dem
                Graphen.` },
        { text: tex('12'),
          why: `Hier wurde abgeleitet statt integriert:
                ${tex("f'(x) = 6x")} und ${tex("f'(2) = 12")}.` },
        { text: tex('\\dfrac{8}{3}'),
          why: `Das ist ${tex('\\frac{x^3}{3}')} bei ${tex('x = 2')}. Beim
                Integrieren von ${tex('3x^2')} kürzt sich die ${tex('3')} aber
                weg, die Stammfunktion ist ${tex('x^3')}.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-vorzeichen', topic: MA,
      text: `Der Graph von ${tex('f')} liegt zwischen ${tex('t = 0')} und
             ${tex('t = 2')} über der ${tex('t')}-Achse und schließt mit ihr die
             Fläche ${tex('3')} ein. Zwischen ${tex('t = 2')} und
             ${tex('t = 3')} liegt er unter der Achse, die eingeschlossene
             Fläche ist ${tex('1')}. Welchen Wert hat
             ${tex('\\displaystyle\\int_0^3 f(t)\\,\\mathrm{d}t')}?`,
      options: [
        { text: tex('2'),
          why: `Flächen unter der Achse zählen im Integral negativ. Es gilt also
                ${tex('3 - 1 = 2')}.` },
        { text: tex('4'),
          why: `Das ist die gesamte eingeschlossene Fläche. Im Integral zählt
                der Teil unter der Achse aber negativ.` },
        { text: tex('3'),
          why: `Hier wurde der Teil unter der Achse weggelassen. Er zählt im
                Integral mit, aber negativ.` },
        { text: tex('-2'),
          why: `Hier sind die Vorzeichen vertauscht. Negativ zählt nur der Teil
                unter der Achse.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-trapez', topic: MA,
      text: `Ein Trapez hat zwei parallele Seiten mit ${tex('4\\,\\text{cm}')}
             und ${tex('6\\,\\text{cm}')}. Ihr Abstand beträgt
             ${tex('3\\,\\text{cm}')}. Wie groß ist die Fläche des Trapezes?`,
      options: [
        { text: tex('15\\,\\text{cm}^2'),
          why: `Die Fläche ist der Mittelwert der parallelen Seiten mal ihr
                Abstand: ${tex('\\frac{4 + 6}{2} \\cdot 3\\,\\text{cm}^2 = 15\\,\\text{cm}^2')}.` },
        { text: tex('30\\,\\text{cm}^2'),
          why: `Hier fehlt das Teilen durch 2. Die Summe der parallelen Seiten
                mal der Abstand ist die Fläche von zwei gleichen Trapezen.` },
        { text: tex('12\\,\\text{cm}^2'),
          why: `Das ist ein Rechteck mit der kürzeren Seite als Höhe. Es liegt
                ganz im Trapez und ist deshalb zu klein.` },
        { text: tex('18\\,\\text{cm}^2'),
          why: `Das ist ein Rechteck mit der längeren Seite als Höhe. Es ragt
                über das Trapez hinaus und ist deshalb zu groß.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-zylinder', topic: MA,
      text: `Ein zylindrischer Behälter hat innen einen Radius von
             ${tex('10\\,\\text{cm}')} und eine Höhe von
             ${tex('50\\,\\text{cm}')}. Wie viel passt hinein?`,
      options: [
        { text: tex('15.7\\,\\text{L}'),
          why: `Das Volumen ist Grundfläche mal Höhe,
                ${tex('\\pi \\cdot (10\\,\\text{cm})^2 \\cdot 50\\,\\text{cm} \\approx 15\\,708\\,\\text{cm}^3')}.
                Ein Liter sind ${tex('1000\\,\\text{cm}^3')}, also passen
                ${tex('15.7\\,\\text{L}')} hinein.` },
        { text: tex('157.1\\,\\text{L}'),
          why: `Hier wurde durch 100 statt durch 1000 geteilt. Ein Liter ist
                ein Kubikdezimeter, also ${tex('1000\\,\\text{cm}^3')}.` },
        { text: tex('31.4\\,\\text{L}'),
          why: `Das ist ${tex('2\\pi r \\cdot h')}, die Mantelfläche in
                Quadratdezimetern. Für das Volumen brauchen wir die
                Kreisfläche ${tex('\\pi r^2')} mal die Höhe.` },
        { text: tex('5.0\\,\\text{L}'),
          why: `Hier fehlt der Faktor ${tex('\\pi')} in der Kreisfläche
                ${tex('\\pi r^2')}.` },
      ],
      correct: 0,
    },

    // ════ Python ════════════════════════════════════════════════════════════
    {
      id: 'py-slicing', topic: PY,
      text: `Was gibt dieser Code aus? ${block(
`a = np.array([1, 2, 3, 4, 5])
print(a[::2])`)}`,
      options: [
        { text: code('[1 3 5]'),
          why: `Ohne Start und Ende nimmt das Slicing das ganze Array. Die Zahl
                nach dem zweiten Doppelpunkt ist die Schrittweite, also wird
                jeder zweite Eintrag ab Index 0 ausgewählt.` },
        { text: code('[1 2]'),
          why: `Das wäre ${code('a[:2]')}, die ersten beiden Einträge. Bei
                ${code('a[::2]')} steht die 2 nach dem zweiten Doppelpunkt und
                ist die Schrittweite.` },
        { text: code('[3 4 5]'),
          why: `Das wäre ${code('a[2:]')}, alles ab Index 2. Bei
                ${code('a[::2]')} ist die 2 die Schrittweite.` },
        { text: code('[2 4]'),
          why: `Das wäre ${code('a[1::2]')}. Ohne Startwert beginnt das Slicing
                bei Index 0, also beim ersten Eintrag.` },
      ],
      correct: 0,
    },
    {
      id: 'py-schleife', topic: PY,
      text: `Was gibt dieser Code aus? ${block(
`werte = np.array([2.0, 4.0, 6.0])
summe = 0.0
for k in range(len(werte) - 1):
    summe = summe + werte[k]
print(summe)`)}`,
      options: [
        { text: code('6.0'),
          why: `${code('len(werte) - 1')} ist 2, die Schleife läuft also nur
                für ${code('k = 0')} und ${code('k = 1')}. Sie addiert 2.0 und
                4.0, der letzte Eintrag fehlt.` },
        { text: code('12.0'),
          why: `Das ist die Summe aller drei Einträge. Wegen
                ${code('range(len(werte) - 1)')} kommt der letzte Eintrag aber
                nicht vor.` },
        { text: code('10.0'),
          why: `Das wäre die Summe mit ${code('werte[k + 1]')}, also 4.0 und
                6.0. Der Code verwendet aber ${code('werte[k]')}.` },
        { text: `Fehlermeldung, weil ${code('k')} über das Ende des Arrays
                 hinausläuft`,
          why: `${code('k')} läuft nur bis 1. Der größte Index im Array ist 2,
                der Zugriff bleibt also im Array.` },
      ],
      correct: 0,
    },
    {
      id: 'py-funktion-array', topic: PY,
      text: `Was gibt dieser Code aus? ${block(
`def querschnitt(r):
    return 3 * r**2

radius = np.array([1.0, 2.0, 3.0])
print(querschnitt(radius))`)}`,
      options: [
        { text: code('[ 3. 12. 27.]'),
          why: `NumPy rechnet auch in einer Funktion elementweise. Jeder Radius
                wird quadriert und mit 3 multipliziert, zurück kommt ein Array
                mit drei Werten.` },
        { text: code('[ 9. 36. 81.]'),
          why: `Das wäre ${code('(3 * r)**2')}. Die Potenz ${code('**')} bindet
                stärker als ${code('*')}, also wird zuerst quadriert und dann mit
                3 multipliziert.` },
        { text: code('42.0'),
          why: `Das ist die Summe der drei Werte. Die Funktion summiert aber
                nicht, sie gibt das ganze Array zurück.` },
        { text: `Fehlermeldung, weil die Funktion nur eine Zahl verarbeiten
                 kann`,
          why: `Die Rechnung in der Funktion funktioniert mit Zahlen und mit
                Arrays gleichermaßen. Mit einem Array rechnet NumPy
                elementweise.` },
      ],
      correct: 0,
    },
    {
      id: 'py-rueckgabe', topic: PY,
      text: `Was gibt dieser Code aus? ${block(
`def min_max(x):
    return np.min(x), np.max(x)

werte = np.array([3.0, 1.0, 4.0])
klein, gross = min_max(werte)
print(gross - klein)`)}`,
      options: [
        { text: code('3.0'),
          why: `Die Funktion gibt zwei Werte zurück, zuerst das Minimum 1.0,
                dann das Maximum 4.0. Die Zuweisung verteilt sie in dieser
                Reihenfolge auf ${code('klein')} und ${code('gross')}, also ist
                die Differenz 3.0.` },
        { text: code('-3.0'),
          why: `Hier wurde die Reihenfolge vertauscht. Der erste Rückgabewert
                landet in der ersten Variablen, also ${code('klein')}.` },
        { text: `Fehlermeldung, weil eine Funktion nur einen Wert zurückgeben
                 kann`,
          why: `Mit ${code('return a, b')} gibt eine Funktion mehrere Werte
                zurück, wie bei der Funktion ${code('stellung()')} in
                Kapitel 5.4.` },
        { text: `Fehlermeldung, weil ${code('klein')} und ${code('gross')}
                 vorher nicht definiert sind`,
          why: `Die Zuweisung legt beide Variablen an, genau wie
                ${code('fig, ax = plt.subplots()')}.` },
      ],
      correct: 0,
    },

    // ════ Physik ════════════════════════════════════════════════════════════
    {
      id: 'ph-energie', topic: PH,
      text: `Eine Wallbox lädt ein E-Auto ${tex('45\\,\\text{min}')} lang mit
             konstant ${tex('11\\,\\text{kW}')}. Wie viel Energie nimmt der
             Akku auf, wenn wir Ladeverluste vernachlässigen?`,
      options: [
        { text: tex('8.25\\,\\text{kWh}'),
          why: `Bei konstanter Leistung ist die Energie Leistung mal Zeit. Mit
                ${tex('45\\,\\text{min} = 0.75\\,\\text{h}')} ergibt sich
                ${tex('11\\,\\text{kW} \\cdot 0.75\\,\\text{h} = 8.25\\,\\text{kWh}')}.` },
        { text: tex('495\\,\\text{kWh}'),
          why: `Hier wurden die Minuten nicht in Stunden umgerechnet.
                ${tex('495')} ist die Energie in Kilowatt mal Minuten.` },
        { text: tex('4.95\\,\\text{kWh}'),
          why: `Hier wurden ${tex('45\\,\\text{min}')} als
                ${tex('0.45\\,\\text{h}')} gerechnet. Eine Stunde hat aber 60
                Minuten, nicht 100.` },
        { text: tex('14.67\\,\\text{kWh}'),
          why: `Hier wurde die Leistung durch die Zeit geteilt. Die Energie ist
                Leistung mal Zeit.` },
      ],
      correct: 0,
    },
    {
      id: 'ph-volumenarbeit', topic: PH,
      text: `Ein Kolben schiebt Luft bei konstant ${tex('2\\,\\text{bar}')} aus
             einem Zylinder. Das Volumen im Zylinder nimmt dabei um
             ${tex('0.5\\,\\text{L}')} ab. Welche Arbeit verrichtet der Kolben?
             Es gilt ${tex('1\\,\\text{bar} = 10^5\\,\\text{Pa}')} und
             ${tex('1\\,\\text{J} = 1\\,\\text{Pa} \\cdot \\text{m}^3')}.`,
      options: [
        { text: tex('100\\,\\text{J}'),
          why: `Bei konstantem Druck ist die Arbeit Druck mal verdrängtes
                Volumen:
                ${tex('2 \\cdot 10^5\\,\\text{Pa} \\cdot 0.5 \\cdot 10^{-3}\\,\\text{m}^3 = 100\\,\\text{J}')}.` },
        { text: tex('1\\,\\text{J}'),
          why: `${tex('2 \\cdot 0.5 = 1')} hat die Einheit Bar mal Liter, nicht
                Joule. Ein Bar mal ein Liter sind ${tex('100\\,\\text{J}')}.` },
        { text: tex('100\\,000\\,\\text{J}'),
          why: `Hier wurde der Liter nicht in Kubikmeter umgerechnet. Ein Liter
                ist ${tex('10^{-3}\\,\\text{m}^3')}.` },
        { text: tex('4\\,\\text{J}'),
          why: `Hier wurde der Druck durch das Volumen geteilt. Die Arbeit ist
                Druck mal verdrängtes Volumen.` },
      ],
      correct: 0,
    },
  ];

  // ── Englische Fassung ──────────────────────────────────────────────────────
  const MA_EN = 'Mathematics', PY_EN = 'Python', PH_EN = 'Physics';

  const poolEn = [
    // ════ Mathematics ═══════════════════════════════════════════════════════
    {
      id: 'ma-stammfunktion', topic: MA_EN,
      text: `What is the value of the integral
             ${tex('\\displaystyle\\int_0^2 3x^2\\,\\mathrm{d}x')}?`,
      options: [
        { text: tex('8'),
          why: `An antiderivative of ${tex('3x^2')} is ${tex('F(x) = x^3')}.
                Hence ${tex('F(2) - F(0) = 8 - 0 = 8')}.` },
        { text: tex('24'),
          why: `This is the function value ${tex('3 \\cdot 2^2 = 12')} at the
                right end times the width ${tex('2')}, i.e. a rectangle. But the
                function increases, so the rectangle is larger than the area
                under the graph.` },
        { text: tex('12'),
          why: `This differentiates instead of integrating:
                ${tex("f'(x) = 6x")} and ${tex("f'(2) = 12")}.` },
        { text: tex('\\dfrac{8}{3}'),
          why: `This is ${tex('\\frac{x^3}{3}')} at ${tex('x = 2')}. When
                integrating ${tex('3x^2')}, however, the ${tex('3')} cancels,
                and the antiderivative is ${tex('x^3')}.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-vorzeichen', topic: MA_EN,
      text: `Between ${tex('t = 0')} and ${tex('t = 2')}, the graph of
             ${tex('f')} lies above the ${tex('t')}-axis and encloses an area
             of ${tex('3')} with it. Between ${tex('t = 2')} and
             ${tex('t = 3')}, it lies below the axis, and the enclosed area is
             ${tex('1')}. What is the value of
             ${tex('\\displaystyle\\int_0^3 f(t)\\,\\mathrm{d}t')}?`,
      options: [
        { text: tex('2'),
          why: `Areas below the axis count negative in the integral. So the
                result is ${tex('3 - 1 = 2')}.` },
        { text: tex('4'),
          why: `This is the total enclosed area. In the integral, however, the
                part below the axis counts negative.` },
        { text: tex('3'),
          why: `This leaves out the part below the axis. It does count in the
                integral, but negative.` },
        { text: tex('-2'),
          why: `The signs are swapped. Only the part below the axis counts
                negative.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-trapez', topic: MA_EN,
      text: `A trapezoid has two parallel sides of ${tex('4\\,\\text{cm}')} and
             ${tex('6\\,\\text{cm}')}. Their distance is
             ${tex('3\\,\\text{cm}')}. What is the area of the trapezoid?`,
      options: [
        { text: tex('15\\,\\text{cm}^2'),
          why: `The area is the mean of the parallel sides times their
                distance: ${tex('\\frac{4 + 6}{2} \\cdot 3\\,\\text{cm}^2 = 15\\,\\text{cm}^2')}.` },
        { text: tex('30\\,\\text{cm}^2'),
          why: `The division by 2 is missing. The sum of the parallel sides
                times the distance is the area of two equal trapezoids.` },
        { text: tex('12\\,\\text{cm}^2'),
          why: `This is a rectangle with the shorter side as its height. It lies
                entirely inside the trapezoid and is therefore too small.` },
        { text: tex('18\\,\\text{cm}^2'),
          why: `This is a rectangle with the longer side as its height. It
                sticks out of the trapezoid and is therefore too large.` },
      ],
      correct: 0,
    },
    {
      id: 'ma-zylinder', topic: MA_EN,
      text: `A cylindrical container has an inner radius of
             ${tex('10\\,\\text{cm}')} and a height of
             ${tex('50\\,\\text{cm}')}. How much does it hold?`,
      options: [
        { text: tex('15.7\\,\\text{L}'),
          why: `The volume is base area times height,
                ${tex('\\pi \\cdot (10\\,\\text{cm})^2 \\cdot 50\\,\\text{cm} \\approx 15\\,708\\,\\text{cm}^3')}.
                One litre is ${tex('1000\\,\\text{cm}^3')}, so it holds
                ${tex('15.7\\,\\text{L}')}.` },
        { text: tex('157.1\\,\\text{L}'),
          why: `This divides by 100 instead of 1000. One litre is a cubic
                decimetre, i.e. ${tex('1000\\,\\text{cm}^3')}.` },
        { text: tex('31.4\\,\\text{L}'),
          why: `This is ${tex('2\\pi r \\cdot h')}, the lateral surface in
                square decimetres. For the volume we need the circle area
                ${tex('\\pi r^2')} times the height.` },
        { text: tex('5.0\\,\\text{L}'),
          why: `The factor ${tex('\\pi')} in the circle area ${tex('\\pi r^2')}
                is missing.` },
      ],
      correct: 0,
    },

    // ════ Python ════════════════════════════════════════════════════════════
    {
      id: 'py-slicing', topic: PY_EN,
      text: `What does this code print? ${block(
`a = np.array([1, 2, 3, 4, 5])
print(a[::2])`)}`,
      options: [
        { text: code('[1 3 5]'),
          why: `Without start and end, the slice covers the whole array. The
                number after the second colon is the step, so every second entry
                is selected, starting at index 0.` },
        { text: code('[1 2]'),
          why: `This would be ${code('a[:2]')}, the first two entries. In
                ${code('a[::2]')} the 2 comes after the second colon and is the
                step.` },
        { text: code('[3 4 5]'),
          why: `This would be ${code('a[2:]')}, everything from index 2. In
                ${code('a[::2]')} the 2 is the step.` },
        { text: code('[2 4]'),
          why: `This would be ${code('a[1::2]')}. Without a start value, the
                slice begins at index 0, i.e. with the first entry.` },
      ],
      correct: 0,
    },
    {
      id: 'py-schleife', topic: PY_EN,
      text: `What does this code print? ${block(
`values = np.array([2.0, 4.0, 6.0])
total = 0.0
for k in range(len(values) - 1):
    total = total + values[k]
print(total)`)}`,
      options: [
        { text: code('6.0'),
          why: `${code('len(values) - 1')} is 2, so the loop only runs for
                ${code('k = 0')} and ${code('k = 1')}. It adds 2.0 and 4.0, the
                last entry is missing.` },
        { text: code('12.0'),
          why: `This is the sum of all three entries. Because of
                ${code('range(len(values) - 1)')}, however, the last entry does
                not occur.` },
        { text: code('10.0'),
          why: `This would be the sum with ${code('values[k + 1]')}, i.e. 4.0
                and 6.0. But the code uses ${code('values[k]')}.` },
        { text: `an error, because ${code('k')} runs past the end of the
                 array`,
          why: `${code('k')} only runs up to 1. The largest index in the array
                is 2, so the access stays inside the array.` },
      ],
      correct: 0,
    },
    {
      id: 'py-funktion-array', topic: PY_EN,
      text: `What does this code print? ${block(
`def cross_section(r):
    return 3 * r**2

radius = np.array([1.0, 2.0, 3.0])
print(cross_section(radius))`)}`,
      options: [
        { text: code('[ 3. 12. 27.]'),
          why: `NumPy computes element by element, also inside a function. Each
                radius is squared and multiplied by 3, and an array with three
                values comes back.` },
        { text: code('[ 9. 36. 81.]'),
          why: `This would be ${code('(3 * r)**2')}. The power ${code('**')}
                binds more strongly than ${code('*')}, so squaring comes first,
                then the multiplication by 3.` },
        { text: code('42.0'),
          why: `This is the sum of the three values. But the function does not
                sum, it returns the whole array.` },
        { text: `an error, because the function can only handle a single
                 number`,
          why: `The calculation inside the function works with numbers and with
                arrays alike. With an array, NumPy computes element by
                element.` },
      ],
      correct: 0,
    },
    {
      id: 'py-rueckgabe', topic: PY_EN,
      text: `What does this code print? ${block(
`def min_max(x):
    return np.min(x), np.max(x)

values = np.array([3.0, 1.0, 4.0])
small, large = min_max(values)
print(large - small)`)}`,
      options: [
        { text: code('3.0'),
          why: `The function returns two values, first the minimum 1.0, then the
                maximum 4.0. The assignment passes them in this order to
                ${code('small')} and ${code('large')}, so the difference is
                3.0.` },
        { text: code('-3.0'),
          why: `The order is swapped. The first return value goes to the first
                variable, i.e. ${code('small')}.` },
        { text: `an error, because a function can only return one value`,
          why: `With ${code('return a, b')} a function returns several values,
                as the function ${code('robot_position()')} in Chapter 5.4
                does.` },
        { text: `an error, because ${code('small')} and ${code('large')} are not
                 defined beforehand`,
          why: `The assignment creates both variables, just like
                ${code('fig, ax = plt.subplots()')}.` },
      ],
      correct: 0,
    },

    // ════ Physics ═══════════════════════════════════════════════════════════
    {
      id: 'ph-energie', topic: PH_EN,
      text: `A wallbox charges an electric car for ${tex('45\\,\\text{min}')}
             at a constant ${tex('11\\,\\text{kW}')}. How much energy does the
             battery take up if we neglect charging losses?`,
      options: [
        { text: tex('8.25\\,\\text{kWh}'),
          why: `At constant power, energy is power times time. With
                ${tex('45\\,\\text{min} = 0.75\\,\\text{h}')} we get
                ${tex('11\\,\\text{kW} \\cdot 0.75\\,\\text{h} = 8.25\\,\\text{kWh}')}.` },
        { text: tex('495\\,\\text{kWh}'),
          why: `The minutes were not converted to hours. ${tex('495')} is the
                energy in kilowatts times minutes.` },
        { text: tex('4.95\\,\\text{kWh}'),
          why: `This takes ${tex('45\\,\\text{min}')} as
                ${tex('0.45\\,\\text{h}')}. But an hour has 60 minutes, not
                100.` },
        { text: tex('14.67\\,\\text{kWh}'),
          why: `This divides the power by the time. Energy is power times
                time.` },
      ],
      correct: 0,
    },
    {
      id: 'ph-volumenarbeit', topic: PH_EN,
      text: `A piston pushes air out of a cylinder at a constant
             ${tex('2\\,\\text{bar}')}. The volume in the cylinder decreases by
             ${tex('0.5\\,\\text{L}')}. How much work does the piston do? Use
             ${tex('1\\,\\text{bar} = 10^5\\,\\text{Pa}')} and
             ${tex('1\\,\\text{J} = 1\\,\\text{Pa} \\cdot \\text{m}^3')}.`,
      options: [
        { text: tex('100\\,\\text{J}'),
          why: `At constant pressure, work is pressure times displaced volume:
                ${tex('2 \\cdot 10^5\\,\\text{Pa} \\cdot 0.5 \\cdot 10^{-3}\\,\\text{m}^3 = 100\\,\\text{J}')}.` },
        { text: tex('1\\,\\text{J}'),
          why: `${tex('2 \\cdot 0.5 = 1')} has the unit bar times litre, not
                joule. One bar times one litre is ${tex('100\\,\\text{J}')}.` },
        { text: tex('100\\,000\\,\\text{J}'),
          why: `The litre was not converted to cubic metres. One litre is
                ${tex('10^{-3}\\,\\text{m}^3')}.` },
        { text: tex('4\\,\\text{J}'),
          why: `This divides the pressure by the volume. Work is pressure times
                displaced volume.` },
      ],
      correct: 0,
    },
  ];

  // ── Texte der Auswertung ───────────────────────────────────────────────────
  const SETTINGS = {
    de: {
      title: 'Vorkenntnis-Check zu Kapitel 9',
      pool: poolDe,
      messages: {
        perfect: 'Alles richtig. Sie sind gut auf Kapitel 9 vorbereitet.',
        good: 'Gut vorbereitet! Was Sie zu den Themen mit Fehlern wiederholen können, steht unter dem Quiz.',
        weak: 'Wiederholen Sie die Themen mit Fehlern mit den Hinweisen unter dem Quiz. Beim nächsten Durchlauf kommen die falsch beantworteten Fragen zuerst.',
      },
    },
    en: {
      title: 'Prerequisite check for Chapter 9',
      pool: poolEn,
      messages: {
        perfect: 'All correct. You are well prepared for Chapter 9.',
        good: 'Well prepared! What to review for the topics with mistakes is listed below the quiz.',
        weak: 'Review the topics with mistakes using the notes below the quiz. In the next round, the questions you got wrong come first.',
      },
    },
  };
  const S = SETTINGS[lang];
</script>

<Quiz title={S.title} pool={S.pool} nShow={S.pool.length} {lang}
      messages={S.messages} storageKey={`anm-chap09-sec00-${lang}`} />
