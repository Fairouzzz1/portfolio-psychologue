# portfolio-psychologue
Portfolio fictif d’une psychologue — site en français, design bleu calme et responsive
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Cabinet de psychologie de Camille Moreau à Lyon">
  <title>Camille Moreau — Psychologue à Lyon</title>

  <style>
    :root {
      --bleu-fonce: #1f4e79;
      --bleu: #4f86b8;
      --bleu-clair: #edf4fa;
      --fond: #f8fbfd;
      --blanc: #ffffff;
      --texte: #253746;
      --gris: #687a86;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--texte);
      background: var(--fond);
      line-height: 1.7;
    }

    h1, h2, h3 {
      line-height: 1.2;
      color: var(--bleu-fonce);
    }

    h2 {
      text-align: center;
      font-size: clamp(2rem, 4vw, 2.7rem);
      margin-bottom: 15px;
    }

    a {
      color: inherit;
    }

    .conteneur {
      width: min(1100px, calc(100% - 40px));
      margin: auto;*

