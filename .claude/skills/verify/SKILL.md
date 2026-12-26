---
name: verify
description: Construit le site, le démarre en local et contrôle les vraies pages. À utiliser avant de livrer un changement de comportement (page, contenu, métadonnées, en-têtes, style, dépendance). Pas pour un changement limité à la documentation ou aux tests.
user-invocable: true
---

# Vérifier le site pour de vrai

Lancer ce bloc en une seule fois depuis la racine du dépôt (si `node_modules` manque : `npm ci`). Le build a besoin du réseau (Google Fonts). Port 4311 occupé : remplacer la première ligne par `PORT=<port libre> bash <<'EOF'`, sans jamais arrêter un processus qu'on n'a pas lancé. Durée : environ une minute.

```bash
bash <<'EOF'
set -u; PORT=${PORT:-4311}; U=http://127.0.0.1:$PORT; T=$(mktemp -d); PID=; KO=0
export NEXT_TELEMETRY_DISABLED=1
trap '[ -n "$PID" ] && kill $PID && wait $PID 2>/dev/null; rm -rf "$T"' EXIT
ok() { if eval "$2"; then echo "ok  $1"; else echo "KO  $1"; KO=1; fi; }
lsof -nP -iTCP:$PORT -sTCP:LISTEN >/dev/null && { echo "KO  port $PORT occupé"; exit 1; }
npm run build || exit 1
node_modules/.bin/next start -H 127.0.0.1 -p $PORT >"$T/log" 2>&1 & PID=$!
for i in $(seq 40); do curl -so /dev/null $U/ && break; kill -0 $PID || break; sleep 0.5; done
kill -0 $PID || { cat "$T/log"; PID=; exit 1; }
page() { ok "$1 : $2" "[ \$(curl -s -D '$T/h' -o '$T/b' -w '%{http_code}' '$U$1') = $2 ]"; }
has() { ok "  contient $1" "grep -qF -- '$1' '$T/b'"; }
page / 200; has '<title>Jules Tranchier |'; has 'rel="canonical" href="https://julestranchier.com"'
has 'application/ld+json'; has 'property="og:image"'; has 'lang="fr"'
ok "  CSP de production" "grep -i '^content-security-policy' '$T/h' | grep -vq unsafe-eval"
ok "  aucun cookie" "! grep -qi '^set-cookie' '$T/h'"
for a in $(grep -o 'href="#[a-z-]*"' "$T/b" | sort -u | cut -d'"' -f2 | tr -d '#'); do has "id=\"$a\""; done
grep -oE '(src|href)="/[^"]*"' "$T/b" | cut -d'"' -f2 | sed 's/&amp;/\&/g' | sort -u >"$T/liens"
while read -r l; do page "$l" 200; done <"$T/liens"
page /cv 200; has '<title>CV — Jules'; has 'canonical" href="https://julestranchier.com/cv"'; has noindex; has 'Télécharger en PDF'
page /mentions-legales 200; has '<title>Mentions légales'; has noindex; has 'aucun cookie ni traceur'
page /page-inexistante 404; page /cv/inexistant 404
page /robots.txt 200; has 'Sitemap: https://julestranchier.com/sitemap.xml'
page /sitemap.xml 200; has 'https://julestranchier.com/cv'
page /opengraph-image 200; ok "  image PNG" "grep -qi '^content-type: image/png' '$T/h'"
ok "aucune erreur serveur" "! grep -iE 'error|⨯' '$T/log'"
[ $KO = 0 ] && echo "TOUT EST OK" || { echo "ÉCHEC"; exit 1; }
EOF
```

Puis `npm test` (bascule du thème, menu mobile, icônes masquées aux lecteurs d'écran). `curl` ne voit ni le rendu ni les interactions : si le changement touche au thème, au menu mobile, aux animations ou à l'impression de `/cv`, le regarder dans un navigateur, en clair et en sombre, ou dire que ce n'est pas fait.

Dire ce qui a été lancé et ce que ça a montré ; si ça ne démarre pas, donner l'erreur.
