# КУБ-КВЕСТ · Печать 7 — Оракул

ПЕЧАТЬ 7 — ОРАКУЛ

Оракул живёт по адресу kube.quest и отвечает на два стука:
  /alpha — последний фрагмент
  /beta  — финальное слово

Но вход завален. Что нужно сделать:

1. Включи привратника:  minikube addons enable ingress
2. Примени oracle.yaml.
3. Подай голос к привратнику (работает с любым драйвером):
     kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
4. Постучи, назвав своё имя:
     curl -H "Host: kube.quest" http://localhost:8080/alpha
     curl -H "Host: kube.quest" http://localhost:8080/beta

Что-то не сходится. Один из стуков Оракул не узнаёт — 404.
Посмотри на правила (kubectl describe ingress kube-ingress),
найди опечатку и исправь.

KUBE

---
Следующий репозиторий откроет преподаватель.
