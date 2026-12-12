<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Salon des Métiers &amp; de l'Orientation — École Al Jabr</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Police Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- React & ReactDOM (UMD) + Babel pour exécuter JSX directement dans le navigateur -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <style>
    body {
      font-family: 'Inter', sans-serif;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 antialiased">
  <div id="root"></div>

  <script type="text/babel">
    const { useEffect, useMemo, useRef, useState } = React;

    /* ============================================================================
       DONNÉES DE CONFIGURATION & RÔLES
    ============================================================================ */
    const ADMIN_DEMO_CODE = 'ADMIN2026';

    const ROLE_META = {
      eleve: {
        label: 'Élève',
        badgeClass: 'bg-sky-50 text-sky-800 border-sky-200'
      },
      parent: {
        label: 'Parent',
        badgeClass: 'bg-amber-50 text-amber-800 border-amber-200'
      },
      alumni: {
        label: 'Ancien élève',
        badgeClass: 'bg-violet-50 text-violet-800 border-violet-200'
      },
      cio: {
        label: 'CIO (Mme Dassouli)',
        badgeClass: 'bg-teal-50 text-teal-800 border-teal-200'
      },
      admin: {
        label: 'Admin',
        badgeClass: 'bg-emerald-50 text-emerald-800 border-emerald-200'
      }
    };

    const DEMO_ACCOUNTS = [
      {
        id: 'acc-asmae',
        name: 'Asmae Habib',
        role: 'eleve',
        detail: 'Élève — Salon des Métiers & Orientation'
      },
      {
        id: 'acc-hanane',
        name: 'Mme Hanane Assfar',
        role: 'parent',
        detail: 'Professeure responsable de projet'
      },
      {
        id: 'acc-omar',
        name: 'Omar Essat',
        role: 'alumni',
        detail: 'Ancien élève — Retour d’expérience'
      },
      {
        id: 'acc-dassouli',
        name: 'Mme Dassouli',
        role: 'cio',
        detail: 'Conseillère d’Orientation (CIO — France)'
      },
      {
        id: 'acc-admin',
        name: 'Admin Salon Al Jabr',
        role: 'admin',
        detail: 'Gestion des actualités & Info Pronote'
      }
    ];

    /* ============================================================================
       MODÉRATION AUTOMATIQUE (ANTI-GROS MOTS)
    ============================================================================ */
    const BANNED_WORDS = [
      'merde', 'con', 'connard', 'connasse', 'pute', 'salope', 'fdp', 'tg',
      'ta gueule', 'gueule', 'nul', 'caca', 'idiot', 'idiote', 'debile',
      'débile', 'encule', 'enculé', 'batard', 'bâtard', 'abruti', 'imbecile',
      'imbécile', 'ferme ta bouche', 'clochard', 'bouffon', 'chiant', 'chier',
      'bordel'
    ];

    function normalizeText(input = '') {
      return String(input)
        .toLowerCase()
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .replace(/[@]/g, 'a')
        .replace(/[0]/g, 'o')
        .replace(/[1!|]/g, 'i')
        .replace(/[3]/g, 'e')
        .replace(/[4]/g, 'a')
        .replace(/[5$]/g, 's')
        .replace(/[7]/g, 't');
    }

    function collapseRepeatedChars(word = '') {
      return word.replace(/([a-z])\1+/g, '$1');
    }

    function moderateText(rawText = '') {
      const cleaned = normalizeText(rawText);
      if (!cleaned.trim()) {
        return { ok: true, matchedTerm: null };
      }

      for (const phrase of BANNED_WORDS) {
        const normPhrase = normalizeText(phrase).trim();
        if (!normPhrase) continue;
        if (normPhrase.includes(' ')) {
          const escapedPhrase = normPhrase
            .split(/\s+/)
            .map((part) => part.replace(/[.*+?^${}()|[\]\\]/g, '\\$&'))
            .join('\\s+');
          const phraseRegex = new RegExp(`(?:^|[^a-z0-9])${escapedPhrase}(?:$|[^a-z0-9])`, 'i');
          if (phraseRegex.test(cleaned)) {
            return { ok: false, matchedTerm: phrase };
          }
        }
      }

      const tokens = cleaned.split(/[^a-z0-9]+/).filter(Boolean);
      for (const token of tokens) {
        const collapsedToken = collapseRepeatedChars(token);
        for (const banned of BANNED_WORDS) {
          const normBanned = normalizeText(banned).trim();
          if (!normBanned || normBanned.includes(' ')) continue;
          const collapsedBanned = collapseRepeatedChars(normBanned);
          if (token === normBanned || collapsedToken === collapsedBanned) {
            return { ok: false, matchedTerm: banned };
          }
        }
      }

      return { ok: true, matchedTerm: null };
    }

    /* ============================================================================
       ACTUALITÉS & INFO PRONOTE
    ============================================================================ */
    const INITIAL_NEWS = [
      {
        id: 'news-asc-1',
        category: 'Info Pronote',
        title: 'Bienvenue à Aljabr Science Club : A.S.C. !',
        date: 'lun. 28 sept.',
        source: 'Activité — JOLIVET Cyril',
        urgent: false,
        autoPosted: true,
        content:
          'Tu es curieux(se), tu aimes comprendre, expérimenter, créer et relever des défis ? Alors le Aljabr Science Club est fait pour toi ! Au programme : Physique, Chimie, Robotique, Technologie, Astronomie, Innovation. Construis des robots, explore l’univers, développe une serre intelligente, découvre l’impression 3D, réalise des expériences scientifiques et transforme tes idées en véritables projets. Devise : Explorer – Expérimenter – Innover.'
      },
      {
        id: 'news-safe-recrut',
        category: 'Info Pronote',
        title: 'Safe Place recrutement',
        date: 'lun. 28 sept.',
        source: 'Activité — JOLIVET Cyril',
        urgent: false,
        autoPosted: true,
        content:
          'Le club Safe Place ouvre officiellement ses portes ! Dédié à la santé mentale et au bien-être au sein de l’établissement, sous l’encadrement de M. Gibert et Mme Amor, afin de promouvoir la bienveillance, l’empathie et la sécurité psychologique. Le club recherche des membres engagés pour rejoindre le bureau et organiser des projets et espaces d’écoute.'
      },
      {
        id: 'news-safe-place',
        category: 'Vie du Salon',
        title: 'Safe Place — Envie d’une pause bienveillante et d’un boost d’énergie positive ?',
        date: 'jeu. 08 oct.',
        source: 'Activité — JOLIVET Cyril',
        urgent: false,
        autoPosted: false,
        content:
          'Ce vendredi 9 octobre, le club Safe Place vous donne rendez-vous dans la cour E lors des récréations de 10h et 16h. Deux animations sont proposées : La Boîte à Mots (message réconfortant) et L’Ardoise d’Expression (mot sur la santé mentale). Tenue en bleu conformément à l’uniforme et carnet de correspondance à emporter.'
      },
      {
        id: 'news-plaidoiries',
        category: 'Conférences',
        title: 'Les Plaidoiries d’Aljabr — Concours « Plaideurs en herbe »',
        date: 'jeu. 19 nov.',
        source: 'Activité — JOLIVET Cyril',
        urgent: false,
        autoPosted: false,
        content:
          'Concours de plaidoirie « Plaideurs en herbe » ouvert aux élèves de Seconde, Première et Terminale, toutes séries confondues, autour de la thématique : le tribunal médiatique. Sélections le samedi 5 décembre 2026 en salle de musique à l’école Al Jabr Oasis (clôture des inscriptions le 30 novembre 2026 via @plaideurs_en_herbe ; appel à 5 bénévoles également lancé).'
      },
      {
        id: 'news-eloquence',
        category: 'Conférences',
        title: 'Ouverture des inscriptions — 7e édition du Concours d’Éloquence de l’École Al Jabr',
        date: 'jeu. 26 nov.',
        source: 'Activité — JOLIVET Cyril',
        urgent: false,
        autoPosted: false,
        content:
          'L’École Al Jabr annonce l’ouverture des candidatures pour la 7e édition de son Concours d’Éloquence. Pour candidater, envoyez une lettre de motivation à eloquencealjabr@gmail.com. Présélections le 12 décembre. Actualités à suivre sur Instagram : @concours_eloquence_aj.'
      },
      {
        id: 'news-hack-futur',
        category: 'Info Pronote',
        title: 'Réunion d’information « Hack ton Futur » (de la 4ème à la Terminale)',
        date: 'jeu. 26 nov.',
        source: 'Divers — COUTON M. • Mme Hanane Assfar',
        urgent: false,
        autoPosted: true,
        content:
          'Réunion d’information sur la 7e édition du concours Hack ton Futur le mardi 1er décembre de 12h à 14h (deux créneaux : 12h-13h / 13h-14h) en salle de permanence, pour les élèves de la 4e à la Terminale. Thème de l’année : DIGITAL VS LIFE. À l’issue de la sélection, 3 équipes demi-finalistes représenteront l’établissement Oasis face aux autres sites Al Jabr. Responsable du projet : Mme Hanane Assfar.'
      }
    ];

    /* ============================================================================
       UNIVERSITÉS EN FRANCE + CATALOGUE MONDIAL (20 PAR FILIÈRE)
    ============================================================================ */
    const FRENCH_UNIVERSITIES = [
      {
        id: 'uni-sorbonne',
        name: 'Sorbonne Université',
        city: 'Paris',
        category: 'Sciences, Lettres & Médecine',
        description:
          'Établissement pluridisciplinaire public d’enseignement supérieur et de recherche issu de la fusion des universités Paris-Sorbonne et Pierre-et-Marie-Curie, réputé en sciences, lettres, humanités et santé.',
        highlights: ['Licences & Masters', 'Faculté de Médecine', 'Recherche internationale'],
        advice: 'Soignez vos résultats de spécialités et votre fiche avenir sur Parcoursup.'
      },
      {
        id: 'uni-psl',
        name: 'Université PSL (Paris Sciences & Lettres)',
        city: 'Paris',
        category: 'Sciences, Ingénierie & Humanités',
        description:
          'Université de recherche réunissant plusieurs grandes écoles et établissements (ENS, Chimie ParisTech, Mines Paris, Dauphine-PSL...) autour de cursus exigeants et interdisciplinaires.',
        highlights: ['Cursus pluridisciplinaires', 'Forte ouverture recherche', 'Double diplômes'],
        advice: 'Idéal pour les profils curieux et solides à l’écrit comme à l’oral.'
      },
      {
        id: 'uni-paris-cite',
        name: 'Université Paris Cité',
        city: 'Paris',
        category: 'Santé, Sciences & Sociétés',
        description:
          'Université pluridisciplinaire structurée autour de la Santé, des Sciences et des Sociétés et Humanités, proposant licences, PASS/LAS et formations paramédicales.',
        highlights: ['PASS / LAS Santé', 'Sciences & Numérique', 'Psychologie & Sciences sociales'],
        advice: 'Comparez attentivement PASS et LAS selon votre méthode de travail.'
      },
      {
        id: 'uni-lyon1',
        name: 'Université Claude Bernard Lyon 1',
        city: 'Lyon',
        category: 'Sciences, Technologie & Santé',
        description:
          'Université publique majeure dédiée aux sciences, aux technologies et aux filières de santé, dotée de nombreux laboratoires de recherche.',
        highlights: ['Sciences & Ingénierie', 'Santé & STAPS', 'Vie étudiante dynamique'],
        advice: 'Vérifiez bien les attendus en mathématiques et sciences selon la licence visée.'
      },
      {
        id: 'uni-bordeaux',
        name: 'Université de Bordeaux',
        city: 'Bordeaux',
        category: 'Sciences, Santé, Droit & Économie',
        description:
          'Grande université pluridisciplinaire reconnue en sciences, santé, droit, économie et transition environnementale.',
        highlights: ['Droit & Économie', 'Sciences & Environnement', 'Santé'],
        advice: 'Comparez licences générales et BUT pour choisir le rythme le plus adapté.'
      },
      {
        id: 'uni-strasbourg',
        name: 'Université de Strasbourg',
        city: 'Strasbourg',
        category: 'Langues, Sciences & Droit',
        description:
          'Université publique européenne reconnue en langues, études européennes, sciences, droit et chimie, avec une forte dimension transfrontalière.',
        highlights: ['Langues & Études européennes', 'Chimie & Sciences', 'Droit'],
        advice: 'Un vrai atout pour les profils ouverts sur les langues et l’Europe.'
      },
      {
        id: 'uni-paris-saclay',
        name: 'Université Paris-Saclay',
        city: 'Orsay / Gif-sur-Yvette',
        category: 'Sciences, Ingénierie & Technologie',
        description:
          'Pôle scientifique et technologique majeur en sciences fondamentales, ingénierie, mathématiques, informatique et recherche.',
        highlights: ['Sciences & Ingénierie', 'Mathématiques & IA', 'Recherche'],
        advice: 'Exige un socle scientifique régulier et de bonnes habitudes de travail.'
      },
      {
        id: 'uni-aix-marseille',
        name: 'Aix-Marseille Université',
        city: 'Aix-en-Provence / Marseille',
        category: 'Sciences, Santé, Droit & Économie',
        description:
          'Grande université francophone offrant un large choix en sciences, santé, droit, économie, gestion et arts/lettres/langues.',
        highlights: ['Multi-campus', 'Santé & Sciences', 'Droit, Éco & Gestion'],
        advice: 'Pratique pour explorer plusieurs filières sur un vaste territoire.'
      },
      {
        id: 'uni-lille',
        name: 'Université de Lille',
        city: 'Lille',
        category: 'Sciences, Santé, Droit & Humanités',
        description:
          'Université pluridisciplinaire couvrant santé, sciences et technologies, droit, économie, gestion et humanités.',
        highlights: ['Santé & Sciences', 'Droit & Gestion', 'Humanités & Langues'],
        advice: 'Repérez bien le portail d’entrée en L1 correspondant à votre projet.'
      },
      {
        id: 'uni-grenoble-alpes',
        name: 'Université Grenoble Alpes (UGA)',
        city: 'Grenoble',
        category: 'Sciences, Ingénierie & Technologie',
        description:
          'Pôle universitaire et scientifique reconnu en informatique, physique, micro/nanotechnologies, environnement et sciences humaines.',
        highlights: ['Informatique & Physique', 'Environnement & Énergie', 'Sciences & Ingénierie'],
        advice: 'Très attractif pour les projets orientés technologie et transition écologique.'
      },
      {
        id: 'uni-montpellier',
        name: 'Université de Montpellier',
        city: 'Montpellier',
        category: 'Santé, Sciences & Économie',
        description:
          'Université active en biologie, écologie, chimie, santé, pharmacie, sciences et gestion/économie.',
        highlights: ['Santé & Biologie', 'Écologie & Sciences', 'Économie & Gestion'],
        advice: 'À envisager si vous visez la santé, le vivant ou l’environnement.'
      },
      {
        id: 'uni-rennes',
        name: 'Université de Rennes',
        city: 'Rennes',
        category: 'Sciences, Numérique, Droit & Philosophie',
        description:
          'Université publique pluridisciplinaire proposant sciences, numérique, informatique, environnement, droit, économie, gestion et philosophie.',
        highlights: ['Numérique & Sciences', 'Droit & Gestion', 'Environnement'],
        advice: 'Offre équilibrée entre licences, BUT et parcours liés au numérique.'
      },
      {
        id: 'uni-nantes',
        name: 'Nantes Université',
        city: 'Nantes',
        category: 'Sciences, Santé, Droit & Arts/Lettres',
        description:
          'Établissement réunissant facultés, écoles d’ingénieurs, santé, droit, économie, lettres et arts.',
        highlights: ['Santé & Sciences', 'Droit & Économie', 'Lettres & Arts'],
        advice: 'Intéressant pour croiser plusieurs disciplines ou construire un projet polyvalent.'
      },
      {
        id: 'uni-toulouse',
        name: 'Université de Toulouse',
        city: 'Toulouse',
        category: 'Sciences, Ingénierie & Aéronautique',
        description:
          'Pôle universitaire dynamique en sciences, mathématiques, informatique, ingénierie, santé, droit et économie.',
        highlights: ['Sciences & Ingénierie', 'Santé & Recherche', 'Économie & Droit'],
        advice: 'Très pertinent pour les filières scientifiques et technologiques.'
      },
      {
        id: 'uni-pantheon-sorbonne',
        name: 'Université Paris 1 Panthéon-Sorbonne',
        city: 'Paris',
        category: 'Droit, Économie & Sciences Humaines',
        description:
          'Université de référence en sciences juridiques, sciences économiques, gestion, histoire, géographie, sciences politiques et arts.',
        highlights: ['Droit & Science politique', 'Économie & Gestion', 'Histoire & Géographie'],
        advice: 'Travaillez l’analyse de textes, la rédaction et la rigueur argumentaire.'
      },
      {
        id: 'uni-pantheon-assas',
        name: 'Université Paris-Panthéon-Assas',
        city: 'Paris',
        category: 'Droit, Économie & Sciences Humaines',
        description:
          'Établissement spécialisé en droit, science politique, économie, gestion et communication/médias.',
        highlights: ['Droit', 'Économie & Gestion', 'Communication & Médias'],
        advice: 'Adapté aux projets centrés sur le droit, la gestion ou les médias.'
      },
      {
        id: 'uni-dauphine',
        name: 'Université Paris Dauphine - PSL',
        city: 'Paris',
        category: 'Économie, Gestion, Finance & Organisation',
        description:
          'Établissement spécialisé dans les sciences des organisations et des décisions : gestion, économie, finance, mathématiques appliquées, informatique et journalisme.',
        highlights: ['Gestion & Finance', 'Économie & Mathématiques', 'Organisation & Décision'],
        advice: 'Soignez la régularité, l’expression écrite et la clarté de votre projet.'
      },
      {
        id: 'uni-lorraine',
        name: 'Université de Lorraine',
        city: 'Nancy / Metz',
        category: 'Sciences, Ingénierie, Droit & Lettres',
        description:
          'Université pluridisciplinaire couvrant sciences et technologies, ingénierie, santé, droit, économie, gestion et lettres/sciences humaines.',
        highlights: ['Sciences & Ingénierie', 'Santé', 'Droit, Éco & Lettres'],
        advice: 'Large palette de formations du premier cycle au master.'
      },
      {
        id: 'uni-caen',
        name: 'Université de Caen Normandie',
        city: 'Caen',
        category: 'Sciences, Santé, Droit & Humanités',
        description:
          'Université publique offrant des formations en sciences, santé, droit, économie, gestion, langues et sciences humaines.',
        highlights: ['Sciences & Santé', 'Droit & Économie', 'Langues & Sciences humaines'],
        advice: 'Mise sur un accompagnement progressif en première année.'
      },
      {
        id: 'uni-poitiers',
        name: 'Université de Poitiers',
        city: 'Poitiers',
        category: 'Droit, Économie & Sciences Humaines',
        description:
          'Université pluridisciplinaire dotée de facultés de droit et sciences sociales, sciences économiques, lettres et langues, et sciences fondamentales et appliquées.',
        highlights: ['Droit & Économie', 'Sciences & Ingénierie', 'Lettres & Langues'],
        advice: 'Bon cadre universitaire pour explorer plusieurs domaines dès la licence.'
      }
    ];

    const UNIVERSITIES_BY_TRACK = {
      Lettres: [
        { name: 'Sorbonne Université', country: 'France', city: 'Paris', lang: 'Français' },
        { name: 'Université Paris 1 Panthéon-Sorbonne', country: 'France', city: 'Paris', lang: 'Français' },
        { name: 'Universidad Complutense de Madrid', country: 'Espagne', city: 'Madrid', lang: 'Espagnol' },
        { name: 'Universidad de Salamanca', country: 'Espagne', city: 'Salamanque', lang: 'Espagnol' },
        { name: 'UCLouvain', country: 'Belgique', city: 'Louvain-la-Neuve', lang: 'Français' },
        { name: 'Universidade de Coimbra', country: 'Portugal', city: 'Coimbra', lang: 'Portugais' },
        { name: 'University of Oxford', country: 'Royaume-Uni', city: 'Oxford', lang: 'Anglais' },
        { name: 'Università di Bologna', country: 'Italie', city: 'Bologne', lang: 'Italien' },
        { name: 'Université de Genève (UNIGE)', country: 'Suisse', city: 'Genève', lang: 'Français' },
        { name: 'Universiteit Leiden', country: 'Pays-Bas', city: 'Leyde', lang: 'Anglais' },
        { name: 'Université McGill', country: 'Canada', city: 'Montréal', lang: 'Français / Anglais' },
        { name: 'Harvard University', country: 'États-Unis', city: 'Cambridge', lang: 'Anglais' },
        { name: 'Université Mohammed V de Rabat', country: 'Maroc', city: 'Rabat', lang: 'Français / Arabe' },
        { name: 'Université Cheikh Anta Diop', country: 'Sénégal', city: 'Dakar', lang: 'Français' },
        { name: 'University of Tokyo (UTokyo)', country: 'Japon', city: 'Tokyo', lang: 'Japonais / Anglais' },
        { name: 'Seoul National University (SNU)', country: 'Corée du Sud', city: 'Séoul', lang: 'Coréen / Anglais' },
        { name: 'University of Melbourne', country: 'Australie', city: 'Melbourne', lang: 'Anglais' },
        { name: 'Universidade de São Paulo (USP)', country: 'Brésil', city: 'São Paulo', lang: 'Portugais' },
        { name: 'Trinity College Dublin', country: 'Irlande', city: 'Dublin', lang: 'Anglais' },
        { name: 'Uppsala University', country: 'Suède', city: 'Uppsala', lang: 'Suédois / Anglais' }
      ],
      Médecine: [
        { name: 'Université Paris Cité (Santé)', country: 'France', city: 'Paris', lang: 'Français' },
        { name: 'Université Claude Bernard Lyon 1', country: 'France', city: 'Lyon', lang: 'Français' },
        { name: 'Universidad de Barcelona', country: 'Espagne', city: 'Barcelone', lang: 'Espagnol' },
        { name: 'Universidad de Navarra', country: 'Espagne', city: 'Pampelune', lang: 'Espagnol' },
        { name: 'Université libre de Bruxelles (ULB)', country: 'Belgique', city: 'Bruxelles', lang: 'Français' },
        { name: 'Universidade do Porto (FMUP)', country: 'Portugal', city: 'Porto', lang: 'Portugais' },
        { name: 'University of Cambridge', country: 'Royaume-Uni', city: 'Cambridge', lang: 'Anglais' },
        { name: 'Karolinska Institutet', country: 'Suède', city: 'Stockholm', lang: 'Suédois / Anglais' },
        { name: 'Universität Zürich (UZH)', country: 'Suisse', city: 'Zurich', lang: 'Allemand' },
        { name: 'Università Vita-Salute San Raffaele', country: 'Italie', city: 'Milan', lang: 'Italien / Anglais' },
        { name: 'University of Toronto', country: 'Canada', city: 'Toronto', lang: 'Anglais' },
        { name: 'Johns Hopkins University', country: 'États-Unis', city: 'Baltimore', lang: 'Anglais' },
        { name: 'Faculté de Médecine et de Pharmacie de Casablanca', country: 'Maroc', city: 'Casablanca', lang: 'Français' },
        { name: 'Université de Tunis El Manar', country: 'Tunisie', city: 'Tunis', lang: 'Français' },
        { name: 'National University of Singapore (NUS)', country: 'Singapour', city: 'Singapour', lang: 'Anglais' },
        { name: 'Kyoto University', country: 'Japon', city: 'Kyoto', lang: 'Japonais / Anglais' },
        { name: 'University of Sydney', country: 'Australie', city: 'Sydney', lang: 'Anglais' },
        { name: 'University of Cape Town (UCT)', country: 'Afrique du Sud', city: 'Le Cap', lang: 'Anglais' },
        { name: 'Erasmus MC Rotterdam', country: 'Pays-Bas', city: 'Rotterdam', lang: 'Néerlandais / Anglais' },
        { name: 'American University of Beirut (AUB)', country: 'Liban', city: 'Beyrouth', lang: 'Anglais' }
      ],
      'Ingénierie & Sciences': [
        { name: 'Université Paris-Saclay', country: 'France', city: 'Gif-sur-Yvette', lang: 'Français' },
        { name: 'Institut Polytechnique de Paris', country: 'France', city: 'Palaiseau', lang: 'Français / Anglais' },
        { name: 'ETH Zürich', country: 'Suisse', city: 'Zurich', lang: 'Allemand / Anglais' },
        { name: 'EPFL (École Polytechnique Fédérale de Lausanne)', country: 'Suisse', city: 'Lausanne', lang: 'Français / Anglais' },
        { name: 'Imperial College London', country: 'Royaume-Uni', city: 'Londres', lang: 'Anglais' },
        { name: 'TU Delft', country: 'Pays-Bas', city: 'Delft', lang: 'Anglais' },
        { name: 'Politecnico di Milano', country: 'Italie', city: 'Milan', lang: 'Italien / Anglais' },
        { name: 'Universidad Politécnica de Madrid (UPM)', country: 'Espagne', city: 'Madrid', lang: 'Espagnol' },
        { name: 'KU Leuven', country: 'Belgique', city: 'Louvain', lang: 'Anglais' },
        { name: 'Instituto Superior Técnico (ULisboa)', country: 'Portugal', city: 'Lisbonne', lang: 'Portugais / Anglais' },
        { name: 'Massachusetts Institute of Technology (MIT)', country: 'États-Unis', city: 'Cambridge', lang: 'Anglais' },
        { name: 'Polytechnique Montréal', country: 'Canada', city: 'Montréal', lang: 'Français' },
        { name: 'École Mohammadia d’Ingénieurs (EMI)', country: 'Maroc', city: 'Rabat', lang: 'Français' },
        { name: 'KAIST', country: 'Corée du Sud', city: 'Daejeon', lang: 'Coréen / Anglais' },
        { name: 'Tsinghua University', country: 'Chine', city: 'Pékin', lang: 'Chinois / Anglais' },
        { name: 'Tokyo Institute of Technology', country: 'Japon', city: 'Tokyo', lang: 'Japonais / Anglais' },
        { name: 'Nanyang Technological University (NTU)', country: 'Singapour', city: 'Singapour', lang: 'Anglais' },
        { name: 'UNSW Sydney', country: 'Australie', city: 'Sydney', lang: 'Anglais' },
        { name: 'KTH Royal Institute of Technology', country: 'Suède', city: 'Stockholm', lang: 'Anglais' },
        { name: 'Indian Institute of Technology Bombay (IITB)', country: 'Inde', city: 'Mumbai', lang: 'Anglais' }
      ],
      'Économie & Management': [
        { name: 'Université Paris Dauphine - PSL', country: 'France', city: 'Paris', lang: 'Français' },
        { name: 'HEC Paris', country: 'France', city: 'Jouy-en-Josas', lang: 'Français / Anglais' },
        { name: 'London School of Economics (LSE)', country: 'Royaume-Uni', city: 'Londres', lang: 'Anglais' },
        { name: 'Università Bocconi', country: 'Italie', city: 'Milan', lang: 'Italien / Anglais' },
        { name: 'IE University', country: 'Espagne', city: 'Madrid', lang: 'Espagnol / Anglais' },
        { name: 'ESADE Business School', country: 'Espagne', city: 'Barcelone', lang: 'Espagnol / Anglais' },
        { name: 'Solvay Brussels School (ULB)', country: 'Belgique', city: 'Bruxelles', lang: 'Français / Anglais' },
        { name: 'Nova School of Business and Economics', country: 'Portugal', city: 'Carcavelos', lang: 'Anglais' },
        { name: 'Universität St.Gallen (HSG)', country: 'Suisse', city: 'Saint-Gall', lang: 'Allemand / Anglais' },
        { name: 'Rotterdam School of Management (Erasmus)', country: 'Pays-Bas', city: 'Rotterdam', lang: 'Anglais' },
        { name: 'Wharton School — University of Pennsylvania', country: 'États-Unis', city: 'Philadelphie', lang: 'Anglais' },
        { name: 'HEC Montréal', country: 'Canada', city: 'Montréal', lang: 'Français / Anglais' },
        { name: 'ISCAE Casablanca', country: 'Maroc', city: 'Casablanca', lang: 'Français' },
        { name: 'Stockholm School of Economics', country: 'Suède', city: 'Stockholm', lang: 'Anglais' },
        { name: 'Copenhagen Business School (CBS)', country: 'Danemark', city: 'Copenhague', lang: 'Anglais' },
        { name: 'University of Hong Kong (HKU)', country: 'Hong Kong', city: 'Hong Kong', lang: 'Anglais' },
        { name: 'Singapore Management University (SMU)', country: 'Singapour', city: 'Singapour', lang: 'Anglais' },
        { name: 'Hitotsubashi University', country: 'Japon', city: 'Tokyo', lang: 'Japonais / Anglais' },
        { name: 'Fundação Getulio Vargas (FGV)', country: 'Brésil', city: 'São Paulo', lang: 'Portugais / Anglais' },
        { name: 'American University in Cairo (AUC)', country: 'Égypte', city: 'Le Caire', lang: 'Anglais' }
      ]
    };

    const GERMAN_UNIVERSITIES = [
      { name: 'Université Louis-et-Maximilien de Munich (LMU)', city: 'Munich', focus: 'Sciences, Humanités & Médecine' },
      { name: 'Université technique de Munich (TUM)', city: 'Munich', focus: 'Ingénierie, Informatique & Sciences' },
      { name: 'Université de Heidelberg', city: 'Heidelberg', focus: 'Sciences du vivant, Médecine & Droit' },
      { name: 'Université Humboldt de Berlin', city: 'Berlin', focus: 'Lettres, Sciences sociales & Sciences' },
      { name: 'Université libre de Berlin (FU Berlin)', city: 'Berlin', focus: 'Sciences humaines, Politique & Langues' },
      { name: 'RWTH Aachen', city: 'Aix-la-Chapelle', focus: 'Ingénierie mécanique, Électrique & Industrielle' },
      { name: 'Institut de technologie de Karlsruhe (KIT)', city: 'Karlsruhe', focus: 'Sciences, Énergie & Ingénierie' },
      { name: 'Université de Fribourg', city: 'Fribourg-en-Brisgau', focus: 'Sciences, Droit & Études européennes' }
    ];

    /* ============================================================================
       QUIZ SPÉCIALITÉS & STMG
    ============================================================================ */
    const QUIZ_QUESTIONS = [
      {
        id: 'q1',
        question: 'Qu’est-ce qui te motive le plus quand tu comprends un sujet nouveau ?',
        options: [
          { key: 'A', label: 'Résoudre des problèmes, faire des expériences ou comprendre comment un système fonctionne.', pole: 'sciences' },
          { key: 'B', label: 'Comprendre comment fonctionne la société, l’économie, les entreprises ou l’actualité.', pole: 'eco_stmg' },
          { key: 'C', label: 'Analyser des textes, débattre, écrire, maîtriser des langues ou explorer la culture.', pole: 'lettres_langues' },
          { key: 'D', label: 'Créer des projets concrets, tester des outils numériques, concevoir ou innover.', pole: 'tech_numerique' }
        ]
      },
      {
        id: 'q2',
        question: 'Quel type d’activité te ressemble le plus en classe ou en projet ?',
        options: [
          { key: 'A', label: 'Manipuler, calculer, observer des phénomènes scientifiques ou biologiques.', pole: 'sciences' },
          { key: 'B', label: 'Débattre d’un enjeu économique, comparer des points de vue, organiser une stratégie.', pole: 'eco_stmg' },
          { key: 'C', label: 'Rédiger, argumenter à l’oral, traduire ou croiser l’histoire et la culture.', pole: 'lettres_langues' },
          { key: 'D', label: 'Fabriquer un prototype, coder, utiliser des logiciels ou résoudre des défis techniques.', pole: 'tech_numerique' }
        ]
      },
      {
        id: 'q3',
        question: 'Dans quel environnement te vois-tu évoluer plus tard ?',
        options: [
          { key: 'A', label: 'Hôpitaux, laboratoires, recherche scientifique, ingénierie ou santé.', pole: 'sciences' },
          { key: 'B', label: 'Entreprises, finance, commerce, gestion, organisations ou management.', pole: 'eco_stmg' },
          { key: 'C', label: 'Journalisme, droit, diplomatie, enseignement, édition, culture ou langues.', pole: 'lettres_langues' },
          { key: 'D', label: 'Tech, numérique, systèmes d’information, énergie, environnement ou projets.', pole: 'tech_numerique' }
        ]
      },
      {
        id: 'q4',
        question: 'Quelle est ta façon préférée de travailler sur un gros projet ?',
        options: [
          { key: 'A', label: 'Avancer avec méthode, preuves, données et protocoles précis.', pole: 'sciences' },
          { key: 'B', label: 'Répartir les rôles, analyser le contexte, convaincre et structurer l’action.', pole: 'eco_stmg' },
          { key: 'C', label: 'Soigner le message, la narration, la nuance et la prise de parole.', pole: 'lettres_langues' },
          { key: 'D', label: 'Tester rapidement, corriger les bugs, bricoler et améliorer en continu.', pole: 'tech_numerique' }
        ]
      },
      {
        id: 'q5',
        question: 'Quel sujet te donnerait envie de lever la main spontanément ?',
        options: [
          { key: 'A', label: 'Comment réagit le corps humain, l’environnement ou la matière.', pole: 'sciences' },
          { key: 'B', label: 'Pourquoi les prix évoluent, comment fonctionne une entreprise ou le marché.', pole: 'eco_stmg' },
          { key: 'C', label: 'Ce qu’une œuvre, une langue ou un discours révèle de l’humain et de l’époque.', pole: 'lettres_langues' },
          { key: 'D', label: 'Comment une technologie transforme notre quotidien ou comment automatiser une tâche.', pole: 'tech_numerique' }
        ]
      },
      {
        id: 'q6',
        question: 'À la fin de ta scolarité, quel type d’études supérieures t’attire le plus ?',
        options: [
          { key: 'A', label: 'Parcours scientifique, santé / médecine, prépa scientifique ou ingénierie.', pole: 'sciences' },
          { key: 'B', label: 'STMG / gestion / commerce, économie-gestion, sciences politiques ou management.', pole: 'eco_stmg' },
          { key: 'C', label: 'Licence lettres/langues/sciences humaines, droit, IEP ou prépa littéraire.', pole: 'lettres_langues' },
          { key: 'D', label: 'Formations scientifiques appliquées, numérique, technologie ou projets pluridisciplinaires.', pole: 'tech_numerique' }
        ]
      }
    ];

    const QUIZ_PROFILES = {
      sciences: {
        title: 'Pôle Sciences, Santé & Laboratoire',
        specialties: ['Mathématiques', 'Physique-Chimie', 'SVT'],
        alternativeTrack: 'Filières scientifiques & santé (PASS/LAS, BUT, licences scientifiques)',
        summary:
          'Tu apprécies l’expérimentation, la rigueur et la compréhension des phénomènes naturels ou scientifiques.'
      },
      eco_stmg: {
        title: 'Pôle Économie, Gestion & STMG',
        specialties: ['SES (Sciences Économiques et Sociales)', 'STMG (Sciences et Technologies du Management et de la Gestion)', 'Mathématiques'],
        alternativeTrack: 'Série STMG (Mercatique, Gestion-Finance, Ressources Humaines, Systèmes d’Information) ou voie générale SES',
        summary:
          'Tu t’intéresses au fonctionnement des organisations, à l’économie, au management, au commerce ou à la gestion de projet.'
      },
      lettres_langues: {
        title: 'Pôle Lettres, Langues & Sciences Humaines',
        specialties: ['HLP (Humanités, Littérature et Philosophie)', 'LLCER (Langues, Littératures et Cultures Étrangères)', 'HGGSP'],
        alternativeTrack: 'Licences Lettres / Langues / Droit / Sciences humaines',
        summary:
          'Tu aimes analyser, rédiger, argumenter, communiquer et explorer différentes cultures ou langues.'
      },
      tech_numerique: {
        title: 'Pôle Numérique, Technologie & STMG / Sciences',
        specialties: ['NSI (Numérique et Sciences Informatiques)', 'Mathématiques', 'STMG (option SIG)'],
        alternativeTrack: 'BUT Informatique / Réseaux, filières technologiques & numériques',
        summary:
          'Tu aimes concevoir des outils, comprendre le numérique, résoudre des problèmes techniques et innover.'
      }
    };

    /* ============================================================================
       FORUM & MESSAGERIE CIO
    ============================================================================ */
    const INITIAL_FORUM_POSTS = [
      {
        id: 'post-1',
        author: 'Asmae Habib',
        role: 'eleve',
        topic: 'Spécialités & Parcoursup',
        date: 'Aujourd’hui',
        content:
          'Bonjour à tous ! J’hésite entre garder SES et choisir STMG pour l’an prochain. Est-ce que certains peuvent partager leur retour sur le rythme et les projets concrets ?',
        replies: [
          {
            id: 'rep-1',
            author: 'Omar Essat',
            role: 'alumni',
            date: 'Il y a 1h',
            content:
              'Salut Asmae ! En STMG, les études de cas sur de vraies entreprises aident beaucoup à comprendre le management et la gestion au concret. N’hésite pas à comparer les programmes avec tes profs et Mme Dassouli.'
          }
        ]
      },
      {
        id: 'post-2',
        author: 'Mme Hanane Assfar',
        role: 'parent',
        topic: 'Projets & Concours',
        date: 'Hier',
        content:
          'Bonjour à la communauté. Les élèves motivés par les projets numériques, l’expression orale ou le travail en équipe peuvent préparer leurs questions pour les stands du salon.',
        replies: []
      }
    ];

    const SAMPLE_STUDENT_QUESTIONS = [
      'Bonjour Mme Dassouli, comment bien choisir entre la voie générale avec SES et la filière STMG ?',
      'Bonjour Mme Dassouli, quelles sont les différences principales entre PASS et LAS pour les études de santé en France ?',
      'Bonjour Mme Dassouli, peut-on intégrer une licence de Droit ou d’Économie-Gestion en France après une terminale STMG ?',
      'Bonjour Mme Dassouli, quels documents ou bilans faut-il préparer avant un entretien d’orientation sur les universités en France ?',
      'Bonjour Mme Dassouli, comment organiser ses vœux en France entre universités publiques, BUT et écoles ?'
    ];

    const INITIAL_CIO_MESSAGES = [
      {
        id: 'cio-welcome',
        senderName: 'Mme Dassouli',
        senderRole: 'cio',
        time: 'Accueil CIO',
        text:
          'Bonjour, je suis Mme Dassouli, conseillère d’orientation. Je vous accompagne sur vos questions d’orientation et d’études supérieures en France (spécialités, STMG, universités, licences, BUT, parcours santé ou droit). Sélectionnez une question type ou rédigez votre message ci-dessous.'
      }
    ];

    const PYTHON_SNT_CODE = `# Module SNT — Modération et filtrage de messages (équivalent Python)
import re
import unicodedata

MOTS_INTERDITS = [
    "merde", "con", "connard", "connasse", "pute", "salope", "fdp", "tg",
    "ta gueule", "gueule", "nul", "caca", "idiot", "idiote", "debile",
    "encule", "batard", "abruti", "imbecile", "ferme ta bouche",
    "clochard", "bouffon", "chiant", "chier", "bordel"
]

def normaliser_texte(texte: str) -> str:
    texte = texte.lower()
    texte = unicodedata.normalize("NFD", texte)
    texte = "".join(ch for ch in texte if unicodedata.category(ch) != "Mn")
    remplacements = {"@": "a", "0": "o", "1": "i", "!": "i", "3": "e", "4": "a", "5": "s", "$": "s", "7": "t"}
    for src, dst in remplacements.items():
        texte = texte.replace(src, dst)
    return texte

def compresser_lettres(mot: str) -> str:
    return re.sub(r"([a-z])\\1+", r"\\1", mot)

def moderer_message(message: str) -> dict:
    normalise = normaliser_texte(message)
    for terme in MOTS_INTERDITS:
        terme_norm = normaliser_texte(terme).strip()
        if " " in terme_norm:
            motif = r"(?:^|[^a-z0-9])" + r"\\s+".join(map(re.escape, terme_norm.split())) + r"(?:$|[^a-z0-9])"
            if re.search(motif, normalise):
                return {"autorise": False, "terme_bloque": terme}

    jetons = [tok for tok in re.split(r"[^a-z0-9]+", normalise) if tok]
    for tok in jetons:
        tok_comp = compresser_lettres(tok)
        for terme in MOTS_INTERDITS:
            terme_norm = normaliser_texte(terme).strip()
            if " " in terme_norm:
                continue
            if tok == terme_norm or tok_comp == compresser_lettres(terme_norm):
                return {"autorise": False, "terme_bloque": terme}

    return {"autorise": True, "terme_bloque": None}
`;

    function App() {
      const [activeTab, setActiveTab] = useState('actus');

      const [currentUser, setCurrentUser] = useState({
        name: 'Asmae Habib',
        role: 'eleve',
        detail: 'Élève — Salon des Métiers & Orientation'
      });
      const [adminUnlocked, setAdminUnlocked] = useState(false);
      const [showAccountModal, setShowAccountModal] = useState(false);
      const [accountNameInput, setAccountNameInput] = useState('');
      const [accountRoleInput, setAccountRoleInput] = useState('eleve');
      const [adminCodeInput, setAdminCodeInput] = useState('');
      const [accountFeedback, setAccountFeedback] = useState('');

      const [newsList, setNewsList] = useState(INITIAL_NEWS);
      const [newsCategoryFilter, setNewsCategoryFilter] = useState('Toutes');
      const [editingNewsId, setEditingNewsId] = useState(null);
      const [newsTitleInput, setNewsTitleInput] = useState('');
      const [newsCategoryInput, setNewsCategoryInput] = useState('Info Pronote');
      const [newsDateInput, setNewsDateInput] = useState('Aujourd’hui');
      const [newsSourceInput, setNewsSourceInput] = useState('Info Pronote — École Al Jabr');
      const [newsContentInput, setNewsContentInput] = useState('');
      const [newsUrgentInput, setNewsUrgentInput] = useState(false);
      const [adminStatusMsg, setAdminStatusMsg] = useState('');

      const [uniSearch, setUniSearch] = useState('');
      const [uniCategory, setUniCategory] = useState('Toutes');
      const [selectedUni, setSelectedUni] = useState(null);
      const [selectedCountryFilter, setSelectedCountryFilter] = useState('Tous');
      const [selectedLanguageFilter, setSelectedLanguageFilter] = useState('Toutes');
      const [selectedTrack20, setSelectedTrack20] = useState('Lettres');

      const [quizAnswers, setQuizAnswers] = useState({});
      const [quizSubmitted, setQuizSubmitted] = useState(false);

      const [posts, setPosts] = useState(INITIAL_FORUM_POSTS);
      const [postTopic, setPostTopic] = useState('Spécialités & Parcoursup');
      const [postContent, setPostContent] = useState('');
      const [roleFilter, setRoleFilter] = useState('tous');
      const [forumAlert, setForumAlert] = useState('');
      const [replyDrafts, setReplyDrafts] = useState({});
      const [replyAlerts, setReplyAlerts] = useState({});

      const [cioMessages, setCioMessages] = useState(INITIAL_CIO_MESSAGES);
      const [cioInput, setCioInput] = useState('');
      const [cioModerationWarning, setCioModerationWarning] = useState('');
      const [cioSentNotice, setCioSentNotice] = useState('');
      const chatEndRef = useRef(null);

      const [showPythonModal, setShowPythonModal] = useState(false);
      const [copiedCode, setCopiedCode] = useState(false);

      useEffect(() => {
        chatEndRef.current?.scrollIntoView({ behavior: 'smooth' });
      }, [cioMessages]);

      const pronoteNormalNews = useMemo(() => {
        return newsList.filter((item) => item.category === 'Info Pronote');
      }, [newsList]);

      const filteredNews = useMemo(() => {
        if (newsCategoryFilter === 'Toutes') return newsList;
        return newsList.filter((item) => item.category === newsCategoryFilter);
      }, [newsList, newsCategoryFilter]);

      const uniCategories = useMemo(() => {
        return ['Toutes', ...Array.from(new Set(FRENCH_UNIVERSITIES.map((u) => u.category)))];
      }, []);

      const filteredUniversities = useMemo(() => {
        return FRENCH_UNIVERSITIES.filter((uni) => {
          const matchesCat = uniCategory === 'Toutes' || uni.category === uniCategory;
          const q = normalizeText(uniSearch).trim();
          const matchesSearch =
            !q ||
            normalizeText(uni.name).includes(q) ||
            normalizeText(uni.city).includes(q) ||
            normalizeText(uni.category).includes(q) ||
            normalizeText(uni.description).includes(q);
          return matchesCat && matchesSearch;
        });
      }, [uniSearch, uniCategory]);

      const filteredTrack20Universities = useMemo(() => {
        const list = UNIVERSITIES_BY_TRACK[selectedTrack20] || [];
        return list.filter((item) => {
          const matchesCountry =
            selectedCountryFilter === 'Tous' || item.country === selectedCountryFilter;
          const matchesLang =
            selectedLanguageFilter === 'Toutes' ||
            item.lang.toLowerCase().includes(selectedLanguageFilter.toLowerCase());
          return matchesCountry && matchesLang;
        });
      }, [selectedTrack20, selectedCountryFilter, selectedLanguageFilter]);

      const availableWorldCountries = useMemo(() => {
        const all = Object.values(UNIVERSITIES_BY_TRACK).flat();
        return ['Tous', ...Array.from(new Set(all.map((u) => u.country))).sort((a, b) => a.localeCompare(b, 'fr'))];
      }, []);

      const availableWorldLanguages = useMemo(() => {
        return ['Toutes', 'Français', 'Anglais', 'Espagnol', 'Portugais', 'Allemand', 'Italien', 'Arabe', 'Japonais', 'Coréen', 'Chinois', 'Suédois', 'Néerlandais'];
      }, []);

      const quizResult = useMemo(() => {
        const scores = {
          sciences: 0,
          eco_stmg: 0,
          lettres_langues: 0,
          tech_numerique: 0
        };
        Object.values(quizAnswers).forEach((pole) => {
          if (Object.prototype.hasOwnProperty.call(scores, pole)) {
            scores[pole] += 1;
          }
        });
        const sorted = Object.entries(scores).sort((a, b) => b[1] - a[1]);
        const topPole = sorted[0]?.[0] || 'eco_stmg';
        return {
          topPole,
          scores,
          profile: QUIZ_PROFILES[topPole]
        };
      }, [quizAnswers]);

      const filteredPosts = useMemo(() => {
        if (roleFilter === 'tous') return posts;
        return posts.filter((p) => p.role === roleFilter);
      }, [posts, roleFilter]);

      function handleSelectDemoAccount(acc) {
        setCurrentUser(acc);
        if (acc.role === 'admin') {
          setAdminUnlocked(true);
        }
        setAccountFeedback('');
        setShowAccountModal(false);
      }

      function handleSaveCustomAccount(e) {
        e.preventDefault();
        const trimmedName = accountNameInput.trim();
        if (!trimmedName) {
          setAccountFeedback('Veuillez saisir un nom ou prénom pour créer le compte.');
          return;
        }
        if (accountRoleInput === 'admin') {
          if (adminCodeInput.trim() !== ADMIN_DEMO_CODE) {
            setAccountFeedback(`Code administrateur invalide. Utilisez "${ADMIN_DEMO_CODE}" pour la démo.`);
            return;
          }
          setAdminUnlocked(true);
        }
        setCurrentUser({
          id: `custom-${Date.now()}`,
          name: trimmedName,
          role: accountRoleInput,
          detail: `Compte ${ROLE_META[accountRoleInput]?.label || accountRoleInput}`
        });
        setAccountNameInput('');
        setAdminCodeInput('');
        setAccountFeedback('');
        setShowAccountModal(false);
      }

      function resetNewsForm() {
        setEditingNewsId(null);
        setNewsTitleInput('');
        setNewsCategoryInput('Info Pronote');
        setNewsDateInput('Aujourd’hui');
        setNewsSourceInput('Info Pronote — École Al Jabr');
        setNewsContentInput('');
        setNewsUrgentInput(false);
      }

      function handleSaveNews(e) {
        e.preventDefault();
        const title = newsTitleInput.trim();
        const content = newsContentInput.trim();
        if (!title || !content) {
          setAdminStatusMsg('Veuillez renseigner au moins un titre et un contenu.');
          return;
        }

        if (editingNewsId) {
          setNewsList((prev) =>
            prev.map((item) =>
              item.id === editingNewsId
                ? {
                    ...item,
                    title,
                    category: newsCategoryInput,
                    date: newsDateInput.trim() || item.date,
                    source: newsSourceInput.trim() || item.source,
                    content,
                    urgent: newsUrgentInput,
                    autoPosted: newsCategoryInput === 'Info Pronote'
                  }
                : item
            )
          );
          setAdminStatusMsg('Actualité mise à jour.');
          resetNewsForm();
          return;
        }

        const newEntry = {
          id: `news-${Date.now()}`,
          title,
          category: newsCategoryInput,
          date: newsDateInput.trim() || 'Aujourd’hui',
          source:
            newsSourceInput.trim() ||
            (newsCategoryInput === 'Info Pronote'
              ? 'Info Pronote — École Al Jabr'
              : 'Administration — Salon des Métiers'),
          urgent: newsUrgentInput,
          autoPosted: newsCategoryInput === 'Info Pronote',
          content
        };

        setNewsList((prev) => [newEntry, ...prev]);
        setAdminStatusMsg(
          newsCategoryInput === 'Info Pronote'
            ? 'Information Pronote ajoutée et affichée automatiquement.'
            : 'Actualité publiée sur le portail.'
        );
        resetNewsForm();
      }

      function handleStartEditNews(item) {
        setEditingNewsId(item.id);
        setNewsTitleInput(item.title);
        setNewsCategoryInput(item.category);
        setNewsDateInput(item.date);
        setNewsSourceInput(item.source);
        setNewsContentInput(item.content);
        setNewsUrgentInput(Boolean(item.urgent));
        setAdminStatusMsg(`Modification de : "${item.title}"`);
      }

      function handleDeleteNews(id) {
        setNewsList((prev) => prev.filter((item) => item.id !== id));
        if (editingNewsId === id) {
          resetNewsForm();
        }
        setAdminStatusMsg('Actualité supprimée.');
      }

      function handleCreatePost(e) {
        e.preventDefault();
        const trimmed = postContent.trim();
        if (!trimmed) {
          setForumAlert('Veuillez écrire un message avant de publier.');
          return;
        }
        const mod = moderateText(trimmed);
        if (!mod.ok) {
          setForumAlert(
            `Message bloqué par la modération : langage inapproprié détecté ("${mod.matchedTerm}").`
          );
          return;
        }

        const newPost = {
          id: `post-${Date.now()}`,
          author: currentUser.name,
          role: currentUser.role,
          topic: postTopic,
          date: 'À l’instant',
          content: trimmed,
          replies: []
        };

        setPosts((prev) => [newPost, ...prev]);
        setPostContent('');
        setForumAlert('');
      }

      function handleAddReply(postId) {
        const raw = (replyDrafts[postId] || '').trim();
        if (!raw) return;

        const mod = moderateText(raw);
        if (!mod.ok) {
          setReplyAlerts((prev) => ({
            ...prev,
            [postId]: `Réponse bloquée par la modération : terme inapproprié ("${mod.matchedTerm}").`
          }));
          return;
        }

        setPosts((prev) =>
          prev.map((post) =>
            post.id === postId
              ? {
                  ...post,
                  replies: [
                    ...post.replies,
                    {
                      id: `rep-${Date.now()}`,
                      author: currentUser.name,
                      role: currentUser.role,
                      date: 'À l’instant',
                      content: raw
                    }
                  ]
                }
              : post
          )
        );
        setReplyDrafts((prev) => ({ ...prev, [postId]: '' }));
        setReplyAlerts((prev) => ({ ...prev, [postId]: '' }));
      }

      function handleSendCioMessage(e) {
        e.preventDefault();
        const trimmed = cioInput.trim();
        if (!trimmed) return;

        const mod = moderateText(trimmed);
        if (!mod.ok) {
          setCioModerationWarning(
            `Message non envoyé : langage inapproprié détecté ("${mod.matchedTerm}"). Veuillez reformuler poliment.`
          );
          setCioSentNotice('');
          return;
        }

        const isCioSpeaking = currentUser.role === 'cio';
        const msg = {
          id: `cio-${Date.now()}`,
          senderName: isCioSpeaking ? 'Mme Dassouli' : currentUser.name,
          senderRole: isCioSpeaking ? 'cio' : currentUser.role,
          time: 'À l’instant',
          text: trimmed
        };

        setCioMessages((prev) => [...prev, msg]);
        setCioInput('');
        setCioModerationWarning('');
        setCioSentNotice(
          isCioSpeaking
            ? 'Réponse publiée par Mme Dassouli (CIO).'
            : 'Message transmis à Mme Dassouli (CIO).'
        );
      }

      function handleCopyPython() {
        const textArea = document.createElement('textarea');
        textArea.value = PYTHON_SNT_CODE;
        document.body.appendChild(textArea);
        textArea.select();
        try {
          document.execCommand('copy');
        } catch (err) {}
        document.body.removeChild(textArea);
        setCopiedCode(true);
        setTimeout(() => setCopiedCode(false), 2000);
      }

      const canManageNews = currentUser.role === 'admin' || adminUnlocked;
      const activeRoleMeta = ROLE_META[currentUser.role] || ROLE_META.eleve;

      const navTabs = [
        { id: 'actus', label: 'Actualités & Info Pronote', emoji: '📰' },
        { id: 'france', label: 'Universités & Filières', emoji: '🏛️' },
        { id: 'allemagne', label: 'Études en Allemagne', emoji: '🇩🇪' },
        { id: 'quiz', label: 'Quiz Spécialités & STMG', emoji: '🧭' },
        { id: 'communaute', label: 'Élèves, Parents & Alumni', emoji: '👥' },
        { id: 'cio', label: 'Messagerie CIO (Mme Dassouli)', emoji: '💬' }
      ];

      return (
        <div className="min-h-screen flex flex-col bg-slate-50 text-slate-900">
          {/* En-tête principal */}
          <header className="bg-slate-900 text-white border-b border-slate-800 sticky top-0 z-30">
            <div className="max-w-7xl mx-auto px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-3">
              <div className="flex items-center gap-3">
                <div className="w-10 h-10 rounded-xl bg-emerald-500/15 border border-emerald-400/30 flex items-center justify-center text-emerald-300 text-lg">
                  🎓
                </div>
                <div>
                  <div className="flex items-center gap-2 flex-wrap">
                    <span className="text-base sm:text-lg font-extrabold tracking-tight">
                      Salon des Métiers &amp; de l’Orientation
                    </span>
                    <span className="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-slate-800 text-slate-300 border border-slate-700">
                      École Al Jabr
                    </span>
                  </div>
                  <p className="text-xs text-slate-400">
                    Portail Élèves • Parents • Anciens Élèves • CIO • Administration
                  </p>
                </div>
              </div>

              <div className="flex items-center gap-2.5 flex-wrap">
                <button
                  type="button"
                  onClick={() => setShowPythonModal(true)}
                  className="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-700 transition-colors"
                >
                  <span className="text-emerald-400 font-mono">&lt;/&gt;</span>
                  Code Python (SNT)
                </button>

                <button
                  type="button"
                  onClick={() => {
                    setAccountFeedback('');
                    setShowAccountModal(true);
                  }}
                  className="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-semibold bg-emerald-500 hover:bg-emerald-400 text-slate-950 transition-colors"
                >
                  <span>👤</span>
                  <span>{currentUser.name}</span>
                  <span className="px-2 py-0.5 rounded-full text-[11px] font-bold bg-slate-950/15">
                    {activeRoleMeta.label}
                  </span>
                </button>
              </div>
            </div>

            {/* Barre de navigation des onglets */}
            <nav className="bg-slate-950/70 border-t border-slate-800/80">
              <div className="max-w-7xl mx-auto px-4 sm:px-6 flex items-center gap-1.5 overflow-x-auto py-2">
                {navTabs.map((tab) => {
                  const isActive = activeTab === tab.id;
                  return (
                    <button
                      key={tab.id}
                      type="button"
                      onClick={() => setActiveTab(tab.id)}
                      className={`inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-semibold whitespace-nowrap transition-colors ${
                        isActive
                          ? 'bg-white text-slate-900 shadow-sm'
                          : 'text-slate-300 hover:text-white hover:bg-slate-800/80'
                      }`}
                    >
                      <span>{tab.emoji}</span>
                      <span>{tab.label}</span>
                    </button>
                  );
                })}
              </div>
            </nav>
          </header>

          {/* Contenu principal */}
          <main className="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8 space-y-6">
            {/* ONGLET 1 : ACTUALITÉS & INFO PRONOTE */}
            {activeTab === 'actus' && (
              <section className="space-y-6">
                <div className="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                  <div>
                    <div className="inline-flex items-center gap-1.5 text-xs font-semibold text-slate-700 bg-slate-100 border border-slate-200 px-3 py-1 rounded-full mb-2">
                      <span>📰</span>
                      Portail d’Actualités &amp; Info Pronote
                    </div>
                    <h1 className="text-xl sm:text-2xl font-bold text-slate-900">
                      Actualités de l’établissement &amp; Informations Pronote
                    </h1>
                    <p className="text-sm text-slate-600 mt-1">
                      Les éléments classés <strong>Info Pronote</strong> s’affichent automatiquement au format standard.
                    </p>
                  </div>

                  <div className="flex items-center gap-2 flex-wrap">
                    {['Toutes', 'Info Pronote', 'Vie du Salon', 'Conférences'].map((cat) => (
                      <button
                        key={cat}
                        type="button"
                        onClick={() => setNewsCategoryFilter(cat)}
                        className={`px-3 py-1.5 rounded-xl text-xs font-semibold border transition-colors ${
                          newsCategoryFilter === cat
                            ? 'bg-slate-900 text-white border-slate-900'
                            : 'bg-white text-slate-700 border-slate-300 hover:bg-slate-50'
                        }`}
                      >
                        {cat}
                      </button>
                    ))}
                  </div>
                </div>

                {/* Bloc automatique Info Pronote */}
                <div className="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
                  <div className="flex items-center justify-between gap-2 flex-wrap">
                    <h2 className="text-base sm:text-lg font-bold text-slate-900 flex items-center gap-2">
                      <span>📌</span>
                      Flux automatique — Info Pronote ({pronoteNormalNews.length})
                    </h2>
                    <span className="text-xs text-slate-500">Affichage automatique normal</span>
                  </div>

                  <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                    {pronoteNormalNews.map((item) => (
                      <article
                        key={`pronote-${item.id}`}
                        className="rounded-xl border border-slate-200 bg-slate-50/70 p-4 flex flex-col justify-between gap-3"
                      >
                        <div className="space-y-1.5">
                          <div className="flex items-center justify-between gap-2 text-xs text-slate-500">
                            <span className="font-semibold text-slate-700">Info Pronote</span>
                            <span>{item.date}</span>
                          </div>
                          <h3 className="text-sm font-bold text-slate-900 leading-snug">{item.title}</h3>
                          <p className="text-xs text-slate-600 leading-relaxed">{item.content}</p>
                        </div>
                        <div className="text-[11px] text-slate-500 border-t border-slate-200/80 pt-2">
                          {item.source}
                        </div>
                      </article>
                    ))}
                  </div>
                </div>

                {/* Espace Admin */}
                {canManageNews && (
                  <div className="bg-white rounded-2xl border border-emerald-200 p-5 sm:p-6 shadow-sm space-y-4">
                    <div className="flex items-center justify-between gap-2 flex-wrap">
                      <div>
                        <span className="inline-flex items-center gap-1.5 text-xs font-bold text-emerald-800 bg-emerald-50 border border-emerald-200 px-2.5 py-0.5 rounded-full">
                          <span>🛡️</span>
                          Espace Administrateur
                        </span>
                        <h2 className="text-lg font-bold text-slate-900 mt-1">
                          {editingNewsId ? 'Modifier une actualité' : 'Publier une nouvelle actualité / Info Pronote'}
                        </h2>
                      </div>
                      {editingNewsId && (
                        <button
                          type="button"
                          onClick={resetNewsForm}
                          className="text-xs font-semibold text-slate-600 hover:text-slate-900 underline"
                        >
                          Annuler la modification
                        </button>
                      )}
                    </div>

                    {adminStatusMsg && (
                      <div className="rounded-xl bg-emerald-50 border border-emerald-200 px-4 py-2.5 text-xs font-semibold text-emerald-900">
                        {adminStatusMsg}
                      </div>
                    )}

                    <form onSubmit={handleSaveNews} className="grid grid-cols-1 md:grid-cols-2 gap-4">
                      <div>
                        <label className="block text-xs font-bold text-slate-700 mb-1">Titre</label>
                        <input
                          type="text"
                          value={newsTitleInput}
                          onChange={(e) => setNewsTitleInput(e.target.value)}
                          placeholder="Ex. Rappel réunion d'orientation"
                          className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"
                        />
                      </div>

                      <div className="grid grid-cols-2 gap-3">
                        <div>
                          <label className="block text-xs font-bold text-slate-700 mb-1">Catégorie</label>
                          <select
                            value={newsCategoryInput}
                            onChange={(e) => setNewsCategoryInput(e.target.value)}
                            className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"
                          >
                            <option value="Info Pronote">Info Pronote</option>
                            <option value="Vie du Salon">Vie du Salon</option>
                            <option value="Conférences">Conférences</option>
                          </select>
                        </div>
                        <div>
                          <label className="block text-xs font-bold text-slate-700 mb-1">Date</label>
                          <input
                            type="text"
                            value={newsDateInput}
                            onChange={(e) => setNewsDateInput(e.target.value)}
                            placeholder="Ex. 12 déc."
                            className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"
                          />
                        </div>
                      </div>

                      <div>
                        <label className="block text-xs font-bold text-slate-700 mb-1">Source / Responsable</label>
                        <input
                          type="text"
                          value={newsSourceInput}
                          onChange={(e) => setNewsSourceInput(e.target.value)}
                          placeholder="Ex. Info Pronote — École Al Jabr"
                          className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"
                        />
                      </div>

                      <div className="flex items-end pb-2">
                        <label className="inline-flex items-center gap-2 text-xs font-semibold text-slate-700 cursor-pointer">
                          <input
                            type="checkbox"
                            checked={newsUrgentInput}
                            onChange={(e) => setNewsUrgentInput(e.target.checked)}
                            className="rounded border-slate-300"
                          />
                          Marquer comme information prioritaire
                        </label>
                      </div>

                      <div className="md:col-span-2">
                        <label className="block text-xs font-bold text-slate-700 mb-1">Contenu</label>
                        <textarea
                          rows={3}
                          value={newsContentInput}
                          onChange={(e) => setNewsContentInput(e.target.value)}
                          placeholder="Rédigez le texte de l'actualité..."
                          className="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"
                        />
                      </div>

                      <div className="md:col-span-2 flex justify-end">
                        <button
                          type="submit"
                          className="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-xs font-bold bg-slate-900 hover:bg-slate-800 text-white transition-colors"
                        >
                          <span>+</span>
                          {editingNewsId ? 'Enregistrer les modifications' : 'Publier l’actualité'}
                        </button>
                      </div>
                    </form>
                  </div>
                )}

                {/* Liste complète filtrée */}
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  {filteredNews.map((item) => (
                    <article
                      key={item.id}
                      className="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between gap-4"
                    >
                      <div className="space-y-2">
                        <div className="flex items-center justify-between gap-2 flex-wrap">
                          <span className="text-xs font-semibold px-2.5 py-1 rounded-full bg-slate-100 text-slate-800 border border-slate-200">
                            {item.category}
                          </span>
                          <span className="text-xs text-slate-500">{item.date}</span>
                        </div>
                        <h3 className="text-base font-bold text-slate-900">{item.title}</h3>
                        <p className="text-sm text-slate-600 leading-relaxed">{item.content}</p>
                      </div>

                      <div className="pt-3 border-t border-slate-100 flex items-center justify-between gap-2 flex-wrap">
                        <span className="text-xs text-slate-500">{item.source}</span>
                        {canManageNews && (
                          <div className="flex items-center gap-2">
                            <button
                              type="button"
                              onClick={() => handleStartEditNews(item)}
                              className="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-xs font-semibold text-slate-700 hover:bg-slate-100 border border-slate-200"
                            >
                              Modifier
                            </button>
                            <button
                              type="button"
                              onClick={() => handleDeleteNews(item.id)}
                              className="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-xs font-semibold text-rose-700 hover:bg-rose-50 border border-rose-200"
                            >
                              Supprimer
                            </button>
                          </div>
                        )}
                      </div>
                    </article>
                  ))}
                </div>
              </section>
            )}

            {/* ONGLET 2 : UNIVERSITÉS & FILIÈRES */}
            {activeTab === 'france' && (
              <section className="space-y-6">
                <div className="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-5">
                  <div>
                    <span className="inline-flex items-center gap-1.5 text-xs font-semibold text-emerald-700 bg-emerald-50 border border-emerald-200 px-3 py-1 rounded-full mb-2">
                      <span>🌍</span>
                      Catalogue Mondial — Tous les pays ({availableWorldCountries.length - 1} pays), Langues &amp; 20 universités par filière
                    </span>
                    <h1 className="text-xl sm:text-2xl font-bold text-slate-900">
                      Universités internationales par pays, langue &amp; filière (20 par filière)
                    </h1>
                    <p className="text-sm text-slate-600 mt-1">
                      Explorez <strong>{availableWorldCountries.length - 1} pays</strong> (Europe, Amérique du Nord, Afrique, Asie-Pacifique, Moyen-Orient) à travers <strong>4 filières</strong> de <strong>20 universités chacune</strong> (80 établissements au total).
                    </p>
                  </div>

                  <div className="grid grid-cols-1 md:grid-cols-3 gap-3 bg-slate-50 border border-slate-200 rounded-2xl p-4">
                    <div>
                      <label className="block text-xs font-bold text-slate-700 mb-1.5">
                        1. Pays ({availableWorldCountries.length - 1} pays disponibles)
                      </label>
                      <select
                        value={selectedCountryFilter}
                        onChange={(e) => setSelectedCountryFilter(e.target.value)}
                        className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white font-medium"
                      >
                        {availableWorldCountries.map((country) => (
                          <option key={country} value={country}>
                            {country === 'Tous' ? `Tous les pays (${availableWorldCountries.length - 1} pays)` : country}
                          </option>
                        ))}
                      </select>
                    </div>

                    <div>
                      <label className="block text-xs font-bold text-slate-700 mb-1.5">2. Langue d’enseignement</label>
                      <select
                        value={selectedLanguageFilter}
                        onChange={(e) => setSelectedLanguageFilter(e.target.value)}
                        className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white font-medium"
                      >
                        {availableWorldLanguages.map((lang) => (
                          <option key={lang} value={lang}>
                            {lang === 'Toutes' ? 'Toutes les langues' : lang}
                          </option>
                        ))}
                      </select>
                    </div>

                    <div>
                      <label className="block text-xs font-bold text-slate-700 mb-1.5">
                        3. Filière (20 universités par filière)
                      </label>
                      <div className="grid grid-cols-2 gap-1.5">
                        {Object.keys(UNIVERSITIES_BY_TRACK).map((track) => (
                          <button
                            key={track}
                            type="button"
                            onClick={() => setSelectedTrack20(track)}
                            className={`py-1.5 px-2.5 rounded-xl text-[11px] font-bold border transition-colors ${
                              selectedTrack20 === track
                                ? 'bg-slate-900 text-white border-slate-900'
                                : 'bg-white text-slate-700 border-slate-300 hover:bg-slate-100'
                            }`}
                          >
                            {track} (20)
                          </button>
                        ))}
                      </div>
                    </div>
                  </div>

                  <div className="space-y-3">
                    <div className="flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
                      <span>
                        Filière sélectionnée : <strong>{selectedTrack20}</strong> (catalogue complet :{' '}
                        {(UNIVERSITIES_BY_TRACK[selectedTrack20] || []).length} universités)
                      </span>
                      <span className="font-semibold text-emerald-800 bg-emerald-50 border border-emerald-200 px-2.5 py-0.5 rounded-full">
                        {filteredTrack20Universities.length} affichée(s)
                      </span>
                    </div>

                    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5">
                      {filteredTrack20Universities.map((item, idx) => (
                        <div
                          key={`${selectedTrack20}-${item.name}-${idx}`}
                          className="rounded-xl border border-slate-200 bg-slate-50/70 p-3 text-xs space-y-1"
                        >
                          <div className="flex items-center justify-between gap-1 text-[11px] font-semibold text-slate-500">
                            <span>
                              #{idx + 1} • {item.country}
                            </span>
                            <span className="text-emerald-700">{item.lang}</span>
                          </div>
                          <div className="font-bold text-slate-900 leading-snug">{item.name}</div>
                          <div className="text-slate-600 text-[11px]">
                            {item.city} • {selectedTrack20}
                          </div>
                        </div>
                      ))}
                    </div>
                  </div>
                </div>

                {/* Catalogue détaillé France */}
                <div className="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-5">
                  <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                    <div>
                      <h2 className="text-lg sm:text-xl font-bold text-slate-900">
                        Fiches détaillées des universités en France
                      </h2>
                      <p className="text-sm text-slate-600 mt-1">
                        Recherchez par ville, nom ou domaine et ouvrez une fiche pour consulter les repères d’orientation.
                      </p>
                    </div>

                    <div className="flex flex-col sm:flex-row gap-2.5">
                      <input
                        type="text"
                        value={uniSearch}
                        onChange={(e) => setUniSearch(e.target.value)}
                        placeholder="Rechercher une université ou ville..."
                        className="px-3.5 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm w-full sm:w-64"
                      />
                      <select
                        value={uniCategory}
                        onChange={(e) => setUniCategory(e.target.value)}
                        className="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white"
                      >
                        {uniCategories.map((cat) => (
                          <option key={cat} value={cat}>
                            {cat}
                          </option>
                        ))}
                      </select>
                    </div>
                  </div>

                  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
                    {filteredUniversities.map((uni) => (
                      <div
                        key={uni.id}
                        className="rounded-2xl border border-slate-200 p-4 flex flex-col justify-between gap-3 hover:border-slate-300 transition-colors"
                      >
                        <div className="space-y-2">
                          <div className="flex items-center justify-between gap-2 text-xs text-slate-500">
                            <span className="font-medium">📍 {uni.city}</span>
                            <span className="font-semibold text-slate-700">{uni.category}</span>
                          </div>
                          <h3 className="text-base font-bold text-slate-900">{uni.name}</h3>
                          <p className="text-xs text-slate-600 leading-relaxed">{uni.description}</p>
                        </div>

                        <div className="space-y-3 pt-2 border-t border-slate-100">
                          <div className="flex flex-wrap gap-1.5">
                            {uni.highlights.map((h) => (
                              <span
                                key={h}
                                className="text-[11px] font-medium px-2 py-0.5 rounded-md bg-slate-100 text-slate-700"
                              >
                                {h}
                              </span>
                            ))}
                          </div>
                          <button
                            type="button"
                            onClick={() => setSelectedUni(uni)}
                            className="w-full py-2 px-3 rounded-xl text-xs font-bold bg-slate-900 hover:bg-slate-800 text-white inline-flex items-center justify-center gap-1.5 transition-colors"
                          >
                            <span>Voir la fiche &amp; conseils</span>
                            <span>→</span>
                          </button>
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              </section>
            )}

            {/* ONGLET 3 : ÉTUDES EN ALLEMAGNE */}
            {activeTab === 'allemagne' && (
              <section className="space-y-6">
                <div className="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
                  <div className="inline-flex items-center gap-1.5 text-xs font-semibold text-amber-800 bg-amber-50 border border-amber-200 px-3 py-1 rounded-full">
                    <span>🇩🇪</span>
                    Espace Professeure d’Allemand — Mme Hamdouch
                  </div>
                  <h1 className="text-xl sm:text-2xl font-bold text-slate-900">
                    Étudier en Allemagne &amp; Événement annuel des étudiants en allemand
                  </h1>
                  <p className="text-sm text-slate-600 leading-relaxed">
                    Les études supérieures publiques en Allemagne offrent de nombreuses opportunités en ingénierie, sciences, économie et langues. Un événement annuel est organisé chaque année pour les étudiants en allemand (avec approche / ressources liées au Goethe-Institut). Si vous souhaitez en savoir plus, contactez directement <strong>Mme Hamdouch</strong>, professeure d’allemand.
                  </p>

                  <div className="rounded-2xl bg-slate-50 border border-slate-200 p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div className="space-y-1">
                      <div className="text-xs font-bold text-slate-500 uppercase tracking-wide">
                        Contact direct — Professeure d’allemand
                      </div>
                      <div className="text-sm font-bold text-slate-900">
                        Mme Hamdouch • hhamdouch@ecolealjabr.com
                      </div>
                      <p className="text-xs text-slate-600">
                        Écrivez à Mme Hamdouch pour obtenir toutes les informations sur l’événement annuel et les parcours en Allemagne.
                      </p>
                    </div>

                    <a
                      href="mailto:hhamdouch@ecolealjabr.com?subject=Renseignements%20-%20%C3%89tudes%20en%20Allemagne%20%26%20%C3%89v%C3%A9nement%20annuel"
                      className="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl text-xs font-bold bg-slate-900 hover:bg-slate-800 text-white shrink-0 transition-colors"
                    >
                      <span>✉️</span>
                      Envoyer un mail à Mme Hamdouch
                    </a>
                  </div>
                </div>

                <div className="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
                  <h2 className="text-lg font-bold text-slate-900">
                    Aperçu condensé d’universités en Allemagne
                  </h2>
                  <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                    {GERMAN_UNIVERSITIES.map((u) => (
                      <div
                        key={u.name}
                        className="rounded-xl border border-slate-200 bg-slate-50/60 p-3.5 space-y-1"
                      >
                        <div className="text-[11px] font-semibold text-slate-500">{u.city}</div>
                        <div className="text-xs font-bold text-slate-900 leading-snug">{u.name}</div>
                        <div className="text-[11px] text-slate-600">{u.focus}</div>
                      </div>
                    ))}
                  </div>
                </div>
              </section>
            )}

            {/* ONGLET 4 : QUIZ SPÉCIALITÉS & STMG */}
            {activeTab === 'quiz' && (
              <section className="space-y-6">
                <div className="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
                  <div className="inline-flex items-center gap-1.5 text-xs font-semibold text-emerald-700 bg-emerald-50 border border-emerald-200 px-3 py-1 rounded-full mb-2">
                    <span>🧭</span>
                    Questionnaire d’orientation (6 questions)
                  </div>
                  <h1 className="text-xl sm:text-2xl font-bold text-slate-900">
                    Quiz : Quelle spécialité ou voie (dont STMG) te correspond ?
                  </h1>
                  <p className="text-sm text-slate-600 mt-1">
                    Réponds aux 6 questions pour identifier ton pôle dominant et découvrir des pistes incluant les spécialités générales et la filière <strong>STMG</strong>.
                  </p>
                </div>

                <div className="space-y-4">
                  {QUIZ_QUESTIONS.map((q, index) => (
                    <div
                      key={q.id}
                      className="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3"
                    >
                      <div className="text-xs font-bold text-slate-500">
                        Question {index + 1} / {QUIZ_QUESTIONS.length}
                      </div>
                      <h2 className="text-sm sm:text-base font-bold text-slate-900">{q.question}</h2>
                      <div className="grid grid-cols-1 md:grid-cols-2 gap-2.5">
                        {q.options.map((opt) => {
                          const selected = quizAnswers[q.id] === opt.pole;
                          return (
                            <button
                              key={opt.key}
                              type="button"
                              onClick={() =>
                                setQuizAnswers((prev) => ({ ...prev, [q.id]: opt.pole }))
                              }
                              className={`text-left p-3.5 rounded-xl border text-xs sm:text-sm transition-colors flex items-start gap-2.5 ${
                                selected
                                  ? 'bg-slate-900 text-white border-slate-900 font-medium'
                                  : 'bg-slate-50/70 text-slate-800 border-slate-200 hover:bg-slate-100'
                              }`}
                            >
                              <span
                                className={`w-6 h-6 rounded-lg text-xs font-bold flex items-center justify-center shrink-0 ${
                                  selected
                                    ? 'bg-emerald-400 text-slate-950'
                                    : 'bg-white text-slate-700 border border-slate-300'
                                }`}
                              >
                                {opt.key}
                              </span>
                              <span>{opt.label}</span>
                            </button>
                          );
                        })}
                      </div>
                    </div>
                  ))}
                </div>

                <div className="flex items-center justify-between gap-3 flex-wrap">
                  <button
                    type="button"
                    onClick={() => {
                      setQuizAnswers({});
                      setQuizSubmitted(false);
                    }}
                    className="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-bold bg-white hover:bg-slate-100 text-slate-700 border border-slate-300"
                  >
                    Réinitialiser le quiz
                  </button>

                  <button
                    type="button"
                    onClick={() => setQuizSubmitted(true)}
                    className="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-xs font-bold bg-emerald-500 hover:bg-emerald-400 text-slate-950"
                  >
                    Afficher ma recommandation
                  </button>
                </div>

                {quizSubmitted && (
                  <div className="bg-white rounded-2xl border-2 border-emerald-400 p-5 sm:p-6 shadow-sm space-y-4">
                    <div className="flex items-center justify-between gap-2 flex-wrap">
                      <div>
                        <span className="text-xs font-bold text-emerald-700 uppercase">
                          Résultat du quiz
                        </span>
                        <h3 className="text-xl font-extrabold text-slate-900">
                          {quizResult.profile.title}
                        </h3>
                      </div>
                      <span className="text-xs font-semibold px-3 py-1 rounded-full bg-slate-100 text-slate-700">
                        {Object.keys(quizAnswers).length} / {QUIZ_QUESTIONS.length} réponses
                      </span>
                    </div>

                    <p className="text-sm text-slate-700">{quizResult.profile.summary}</p>

                    <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                      <div className="rounded-xl bg-slate-50 border border-slate-200 p-4 space-y-2">
                        <div className="text-xs font-bold text-slate-900">
                          Spécialités / pistes suggérées
                        </div>
                        <ul className="space-y-1 text-xs text-slate-700 list-disc list-inside">
                          {quizResult.profile.specialties.map((sp) => (
                            <li key={sp}>{sp}</li>
                          ))}
                        </ul>
                      </div>

                      <div className="rounded-xl bg-emerald-50/70 border border-emerald-200 p-4 space-y-2">
                        <div className="text-xs font-bold text-emerald-950">
                          Filière &amp; voie complémentaire (dont STMG)
                        </div>
                        <p className="text-xs text-emerald-900 leading-relaxed">
                          {quizResult.profile.alternativeTrack}
                        </p>
                      </div>
                    </div>
                  </div>
                )}
              </section>
            )}

            {/* ONGLET 5 : ÉLÈVES, PARENTS & ALUMNI */}
            {activeTab === 'communaute' && (
              <section className="space-y-6">
                <div className="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
                  <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                      <h1 className="text-xl sm:text-2xl font-bold text-slate-900">
                        Échanges Élèves, Parents &amp; Anciens Élèves
                      </h1>
                      <p className="text-sm text-slate-600 mt-1">
                        Partagez vos questions et retours d’expérience. Tous les messages et réponses sont soumis à la modération automatique.
                      </p>
                    </div>

                    <div className="flex items-center gap-1.5 flex-wrap">
                      {[
                        { key: 'tous', label: 'Tous' },
                        { key: 'eleve', label: 'Élèves' },
                        { key: 'parent', label: 'Parents' },
                        { key: 'alumni', label: 'Anciens élèves' }
                      ].map((f) => (
                        <button
                          key={f.key}
                          type="button"
                          onClick={() => setRoleFilter(f.key)}
                          className={`px-3 py-1.5 rounded-xl text-xs font-semibold border ${
                            roleFilter === f.key
                              ? 'bg-slate-900 text-white border-slate-900'
                              : 'bg-white text-slate-700 border-slate-300 hover:bg-slate-50'
                          }`}
                        >
                          {f.label}
                        </button>
                      ))}
                    </div>
                  </div>

                  {forumAlert && (
                    <div className="rounded-xl bg-rose-50 border border-rose-200 px-4 py-3 text-xs font-semibold text-rose-800">
                      ⚠️ {forumAlert}
                    </div>
                  )}

                  <form onSubmit={handleCreatePost} className="space-y-3 bg-slate-50 border border-slate-200 rounded-2xl p-4">
                    <div className="flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
                      <span>
                        Publication en tant que <strong>{currentUser.name}</strong> ({activeRoleMeta.label})
                      </span>
                      <select
                        value={postTopic}
                        onChange={(e) => setPostTopic(e.target.value)}
                        className="px-3 py-1.5 rounded-lg border border-slate-300 bg-white text-xs font-medium"
                      >
                        <option value="Spécialités & Parcoursup">Spécialités &amp; Parcoursup</option>
                        <option value="Filière STMG">Filière STMG</option>
                        <option value="Projets & Concours">Projets &amp; Concours</option>
                        <option value="Vie étudiante">Vie étudiante</option>
                      </select>
                    </div>

                    <textarea
                      rows={3}
                      value={postContent}
                      onChange={(e) => setPostContent(e.target.value)}
                      placeholder="Posez une question ou partagez un conseil..."
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm"
                    />

                    <div className="flex justify-end">
                      <button
                        type="submit"
                        className="inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs font-bold bg-slate-900 hover:bg-slate-800 text-white"
                      >
                        Publier le message
                      </button>
                    </div>
                  </form>
                </div>

                <div className="space-y-4">
                  {filteredPosts.map((post) => {
                    const pRole = ROLE_META[post.role] || ROLE_META.eleve;
                    return (
                      <article
                        key={post.id}
                        className="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-4"
                      >
                        <div className="flex items-center justify-between gap-2 flex-wrap">
                          <div className="flex items-center gap-2 flex-wrap">
                            <span className="text-sm font-bold text-slate-900">{post.author}</span>
                            <span className={`text-[11px] font-semibold px-2.5 py-0.5 rounded-full border ${pRole.badgeClass}`}>
                              {pRole.label}
                            </span>
                            <span className="text-xs px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-700 font-medium">
                              {post.topic}
                            </span>
                          </div>
                          <span className="text-xs text-slate-500">{post.date}</span>
                        </div>

                        <p className="text-sm text-slate-700 leading-relaxed">{post.content}</p>

                        {post.replies.length > 0 && (
                          <div className="space-y-2 pl-4 border-l-2 border-slate-200">
                            {post.replies.map((rep) => {
                              const rMeta = ROLE_META[rep.role] || ROLE_META.eleve;
                              return (
                                <div key={rep.id} className="rounded-xl bg-slate-50 p-3 space-y-1">
                                  <div className="flex items-center justify-between gap-2 text-xs">
                                    <div className="flex items-center gap-2">
                                      <span className="font-bold text-slate-800">{rep.author}</span>
                                      <span className={`text-[10px] font-semibold px-2 py-0.5 rounded-full border ${rMeta.badgeClass}`}>
                                        {rMeta.label}
                                      </span>
                                    </div>
                                    <span className="text-slate-400">{rep.date}</span>
                                  </div>
                                  <p className="text-xs text-slate-700">{rep.content}</p>
                                </div>
                              );
                            })}
                          </div>
                        )}

                        {replyAlerts[post.id] && (
                          <div className="rounded-xl bg-rose-50 border border-rose-200 px-3 py-2 text-xs font-semibold text-rose-800">
                            ⚠️ {replyAlerts[post.id]}
                          </div>
                        )}

                        <div className="flex items-center gap-2">
                          <input
                            type="text"
                            value={replyDrafts[post.id] || ''}
                            onChange={(e) =>
                              setReplyDrafts((prev) => ({ ...prev, [post.id]: e.target.value }))
                            }
                            placeholder="Écrire une réponse..."
                            className="flex-1 px-3.5 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm"
                          />
                          <button
                            type="button"
                            onClick={() => handleAddReply(post.id)}
                            className="px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-900 hover:bg-slate-800 text-white"
                          >
                            Répondre
                          </button>
                        </div>
                      </article>
                    );
                  })}
                </div>
              </section>
            )}

            {/* ONGLET 6 : MESSAGERIE CIO (MME DASSOULI) */}
            {activeTab === 'cio' && (
              <section className="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div className="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-4">
                  <div>
                    <h1 className="text-lg font-bold text-slate-900">
                      Conseillère d’Orientation — Mme Dassouli
                    </h1>
                    <p className="text-xs text-slate-600 mt-1">
                      Messagerie humaine (aucune réponse automatique d’IA). Passez sur le profil <strong>CIO (Mme Dassouli)</strong> pour rédiger les réponses de la conseillère.
                    </p>
                  </div>

                  <button
                    type="button"
                    onClick={() => {
                      const nextIsCio = currentUser.role !== 'cio';
                      setCurrentUser(
                        nextIsCio
                          ? DEMO_ACCOUNTS.find((a) => a.role === 'cio')
                          : DEMO_ACCOUNTS[0]
                      );
                    }}
                    className="w-full py-2 px-3 rounded-xl text-xs font-bold border border-slate-300 hover:bg-slate-50 text-slate-800"
                  >
                    {currentUser.role === 'cio'
                      ? 'Revenir au profil Élève (Asmae Habib)'
                      : 'Passer en profil CIO (Mme Dassouli)'}
                  </button>

                  <div className="space-y-2 pt-2 border-t border-slate-100">
                    <div className="text-xs font-bold text-slate-700">
                      5 questions types d’élèves (France)
                    </div>
                    {SAMPLE_STUDENT_QUESTIONS.map((q, idx) => (
                      <button
                        key={idx}
                        type="button"
                        onClick={() => setCioInput(q)}
                        className="w-full text-left p-3 rounded-xl border border-slate-200 hover:bg-slate-50 text-xs text-slate-700 leading-relaxed transition-colors"
                      >
                        <span className="font-bold text-slate-900">Q{idx + 1}. </span>
                        {q}
                      </button>
                    ))}
                  </div>
                </div>

                <div className="lg:col-span-2 bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between gap-4 min-h-[480px]">
                  <div className="space-y-3 overflow-y-auto max-h-[420px] pr-1">
                    {cioMessages.map((m) => {
                      const isCio = m.senderRole === 'cio';
                      return (
                        <div
                          key={m.id}
                          className={`rounded-2xl p-4 border text-sm space-y-1 ${
                            isCio
                              ? 'bg-teal-50/70 border-teal-200 text-slate-900'
                              : 'bg-slate-50 border-slate-200 text-slate-900'
                          }`}
                        >
                          <div className="flex items-center justify-between gap-2 text-xs">
                            <span className="font-bold">
                              {m.senderName}{' '}
                              <span className="font-normal text-slate-500">
                                ({ROLE_META[m.senderRole]?.label || m.senderRole})
                              </span>
                            </span>
                            <span className="text-slate-400">{m.time}</span>
                          </div>
                          <p className="text-xs sm:text-sm leading-relaxed">{m.text}</p>
                        </div>
                      );
                    })}
                    <div ref={chatEndRef} />
                  </div>

                  <div className="space-y-2 pt-3 border-t border-slate-100">
                    {cioModerationWarning && (
                      <div className="rounded-xl bg-rose-50 border border-rose-200 px-3.5 py-2 text-xs font-semibold text-rose-800">
                        ⚠️ {cioModerationWarning}
                      </div>
                    )}
                    {cioSentNotice && !cioModerationWarning && (
                      <div className="rounded-xl bg-emerald-50 border border-emerald-200 px-3.5 py-2 text-xs font-semibold text-emerald-800">
                        ✓ {cioSentNotice}
                      </div>
                    )}

                    <form onSubmit={handleSendCioMessage} className="flex items-center gap-2">
                      <input
                        type="text"
                        value={cioInput}
                        onChange={(e) => setCioInput(e.target.value)}
                        placeholder={
                          currentUser.role === 'cio'
                            ? 'Rédiger la réponse de Mme Dassouli...'
                            : 'Écrire un message à Mme Dassouli (orientation en France)...'
                        }
                        className="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
                      />
                      <button
                        type="submit"
                        className="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-bold bg-slate-900 hover:bg-slate-800 text-white"
                      >
                        Envoyer
                      </button>
                    </form>
                  </div>
                </div>
              </section>
            )}
          </main>

          {/* Modale Fiche Université France */}
          {selectedUni && (
            <div className="fixed inset-0 z-50 bg-slate-950/60 flex items-center justify-center p-4">
              <div className="bg-white rounded-2xl max-w-lg w-full p-6 border border-slate-200 shadow-xl space-y-4">
                <div className="flex items-start justify-between gap-3">
                  <div>
                    <div className="text-xs font-semibold text-slate-500">
                      {selectedUni.city} • {selectedUni.category}
                    </div>
                    <h3 className="text-lg font-bold text-slate-900 mt-0.5">{selectedUni.name}</h3>
                  </div>
                  <button
                    type="button"
                    onClick={() => setSelectedUni(null)}
                    className="px-2 py-1 rounded-lg text-slate-500 hover:bg-slate-100 text-xs font-bold"
                  >
                    ✕
                  </button>
                </div>

                <p className="text-sm text-slate-700 leading-relaxed">{selectedUni.description}</p>

                <div className="rounded-xl bg-amber-50 border border-amber-200 p-3.5 text-xs text-amber-950">
                  <strong>Repère d’orientation :</strong> {selectedUni.advice}
                </div>

                <div className="flex justify-end">
                  <button
                    type="button"
                    onClick={() => setSelectedUni(null)}
                    className="px-4 py-2 rounded-xl text-xs font-bold bg-slate-900 text-white"
                  >
                    Fermer
                  </button>
                </div>
              </div>
            </div>
          )}

          {/* Modale Comptes & Rôles */}
          {showAccountModal && (
            <div className="fixed inset-0 z-50 bg-slate-950/60 flex items-center justify-center p-4">
              <div className="bg-white rounded-2xl max-w-xl w-full p-6 border border-slate-200 shadow-xl space-y-5 max-h-[90vh] overflow-y-auto">
                <div className="flex items-center justify-between gap-3">
                  <div>
                    <h3 className="text-lg font-bold text-slate-900">
                      Comptes &amp; Reconnaissance des Rôles
                    </h3>
                    <p className="text-xs text-slate-600">
                      Choisissez un profil existant ou créez un compte avec son rôle.
                    </p>
                  </div>
                  <button
                    type="button"
                    onClick={() => setShowAccountModal(false)}
                    className="px-2 py-1 rounded-lg text-slate-500 hover:bg-slate-100 text-xs font-bold"
                  >
                    ✕
                  </button>
                </div>

                <div className="space-y-2">
                  <div className="text-xs font-bold text-slate-700">Profils rapides</div>
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    {DEMO_ACCOUNTS.map((acc) => {
                      const meta = ROLE_META[acc.role] || ROLE_META.eleve;
                      return (
                        <button
                          key={acc.id}
                          type="button"
                          onClick={() => handleSelectDemoAccount(acc)}
                          className="text-left p-3 rounded-xl border border-slate-200 hover:border-slate-400 bg-slate-50/70 space-y-1"
                        >
                          <div className="flex items-center justify-between gap-2">
                            <span className="text-xs font-bold text-slate-900">{acc.name}</span>
                            <span className={`text-[10px] font-semibold px-2 py-0.5 rounded-full border ${meta.badgeClass}`}>
                              {meta.label}
                            </span>
                          </div>
                          <div className="text-[11px] text-slate-600">{acc.detail}</div>
                        </button>
                      );
                    })}
                  </div>
                </div>

                <form onSubmit={handleSaveCustomAccount} className="space-y-3 pt-3 border-t border-slate-200">
                  <div className="text-xs font-bold text-slate-700">
                    Créer un compte personnalisé
                  </div>

                  {accountFeedback && (
                    <div className="rounded-xl bg-rose-50 border border-rose-200 px-3 py-2 text-xs font-semibold text-rose-800">
                      {accountFeedback}
                    </div>
                  )}

                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                      <label className="block text-xs font-semibold text-slate-700 mb-1">
                        Nom complet
                      </label>
                      <input
                        type="text"
                        value={accountNameInput}
                        onChange={(e) => setAccountNameInput(e.target.value)}
                        placeholder="Ex. Yasmine Benali"
                        className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm"
                      />
                    </div>
                    <div>
                      <label className="block text-xs font-semibold text-slate-700 mb-1">
                        Rôle reconnu
                      </label>
                      <select
                        value={accountRoleInput}
                        onChange={(e) => setAccountRoleInput(e.target.value)}
                        className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white"
                      >
                        <option value="eleve">Élève</option>
                        <option value="parent">Parent</option>
                        <option value="alumni">Ancien élève</option>
                        <option value="cio">CIO (Mme Dassouli)</option>
                        <option value="admin">Admin</option>
                      </select>
                    </div>
                  </div>

                  {accountRoleInput === 'admin' && (
                    <div>
                      <label className="block text-xs font-semibold text-slate-700 mb-1">
                        Code Admin démo ({ADMIN_DEMO_CODE})
                      </label>
                      <input
                        type="text"
                        value={adminCodeInput}
                        onChange={(e) => setAdminCodeInput(e.target.value)}
                        placeholder={ADMIN_DEMO_CODE}
                        className="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm"
                      />
                    </div>
                  )}

                  <div className="flex justify-end gap-2">
                    <button
                      type="button"
                      onClick={() => setShowAccountModal(false)}
                      className="px-4 py-2 rounded-xl text-xs font-semibold text-slate-700 hover:bg-slate-100"
                    >
                      Annuler
                    </button>
                    <button
                      type="submit"
                      className="px-4 py-2 rounded-xl text-xs font-bold bg-slate-900 hover:bg-slate-800 text-white"
                    >
                      Valider le compte
                    </button>
                  </div>
                </form>
              </div>
            </div>
          )}

          {/* Modale Code Python (SNT) */}
          {showPythonModal && (
            <div className="fixed inset-0 z-50 bg-slate-950/60 flex items-center justify-center p-4">
              <div className="bg-white rounded-2xl max-w-3xl w-full p-6 border border-slate-200 shadow-xl space-y-4 max-h-[90vh] flex flex-col">
                <div className="flex items-center justify-between gap-3">
                  <div>
                    <h3 className="text-lg font-bold text-slate-900">
                      Module Python — Modération &amp; Filtrage (SNT)
                    </h3>
                    <p className="text-xs text-slate-600">
                      Script illustrant la normalisation, la compression des lettres répétées et le filtrage de messages.
                    </p>
                  </div>
                  <div className="flex items-center gap-2">
                    <button
                      type="button"
                      onClick={handleCopyPython}
                      className="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-800"
                    >
                      {copiedCode ? '✓ Copié' : 'Copier'}
                    </button>
                    <button
                      type="button"
                      onClick={() => setShowPythonModal(false)}
                      className="px-2 py-1 rounded-lg text-slate-500 hover:bg-slate-100 text-xs font-bold"
                    >
                      ✕
                    </button>
                  </div>
                </div>

                <pre className="flex-1 overflow-auto rounded-xl bg-slate-950 text-slate-100 p-4 text-xs leading-relaxed">
                  <code>{PYTHON_SNT_CODE}</code>
                </pre>
              </div>
            </div>
          )}
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<App />);
  </script>
</body>
</html>
