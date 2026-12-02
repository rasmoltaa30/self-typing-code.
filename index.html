<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Infinite Self-Typing Code</title>
  <style>
    body {
      background: #0d1117;
      color: #c9d1d9;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      padding: 2rem;
      margin: 0;
    }
    pre {
      white-space: pre-wrap;
      line-height: 1.5;
      font-size: 15px;
    }
    .cursor {
      display: inline-block;
      width: 9px;
      background: #58a6ff;
      animation: blink 0.8s step-end infinite;
    }
    @keyframes blink {
      50% { opacity: 0; }
    }
  </style>
</head>
<body>
  <pre><code id="code-output"></code><span class="cursor">&nbsp;</span></pre>

  <script>
    const snippets = [
`function pulse(tick = 0) {
  const signal = Math.sin(tick * 0.25).toFixed(3);
  console.log(\frame=\${tick} signal=\${signal}\);
  return pulse(tick + 1);
}`,
`async function streamLoop(step = 1) {
  for await (const chunk of generateBlocks(step)) {
    process(chunk);
  }
  return streamLoop(step + 1);
}`
    ];

    const output = document.getElementById("code-output");
    let snippetIndex = 0;
    let charIndex = 0;
    let deleting = false;

    function tick() {
      const current = snippets[snippetIndex];

      if (!deleting) {
        charIndex++;
        output.textContent = current.slice(0, charIndex);

        if (charIndex === current.length) {
          deleting = true;
          setTimeout(tick, 1200);
          return;
        }
        setTimeout(tick, 35);
      } else {
        charIndex--;
        output.textContent = current.slice(0, charIndex);

        if (charIndex === 0) {
          deleting = false;
          snippetIndex = (snippetIndex + 1) % snippets.length;
          setTimeout(tick, 400);
          return;
        }
        setTimeout(tick, 12);
      }
    }

    tick();
  </script>
</body>
</html>
