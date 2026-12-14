# DevOps Capstone — qo'llanma

Fayllarni repongizdagi xuddi shu joylarga qo'ying (shablondagi fayllarni almashtiring).
`<user>/<repo>` o'rniga o'z GitHub repo nomingizni yozing.

## 0. requirements.txt ga qo'shing (agar yo'q bo'lsa)
```
Flask-Talisman
Flask-Cors
```

## 1. README.md boshiga (Task 1)
```markdown
# Customer Accounts Microservice
![Build Status](https://github.com/<user>/<repo>/actions/workflows/ci-build.yaml/badge.svg)
```

## 2. Qaysi fayl qaysi topshiriq uchun
| Fayl | Task |
|---|---|
| README.md | 1 |
| .github/ISSUE_TEMPLATE/user-story.md | 2 |
| setup.cfg | 7 |
| service/routes.py | 9–17 (CRUD) |
| .github/workflows/ci-build.yaml | 19, 21 |
| service/__init__.py | 22 |
| tests/test_routes.py | 23 |
| Dockerfile | 29 |
| deploy/deployment.yaml, deploy/service.yaml | 31 |
| .tekton/*.yaml | 32 |

## 3. Lokal ishga tushirish va REST natijalari (Task 13–17)
```bash
make db          # yoki: docker run -d --name postgresql -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:alpine
flask run -p 8000   # yoki: honcho start
```
Boshqa terminalda:
```bash
curl -i -X POST http://localhost:8000/accounts -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@doe.com","address":"123 Main St.","phone_number":"98765432","date_joined":"2023-02-16"}' | tee rest-create-done
curl -i -X GET http://localhost:8000/accounts | tee rest-list-done
curl -i -X GET http://localhost:8000/accounts/1 | tee rest-read-done
curl -i -X PUT http://localhost:8000/accounts/1 -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@doe.com","address":"456 Oak St.","phone_number":"98765432","date_joined":"2023-02-16"}' | tee rest-update-done
curl -i -X DELETE http://localhost:8000/accounts/1 | tee rest-delete-done
```

## 4. Testlar (Task 23)
```bash
nosetests -v --with-spec --spec-color 2>&1 | tee security-headers-done
flake8 service --count --max-complexity=10 --max-line-length=127 --statistics
```

## 5. CI (Task 19)
`git push` qiling → GitHub Actions yashil bo'lsin → loglarni nusxalang:
```bash
gh run view --log | tee ci-workflow-done
```

## 6. Docker va Kubernetes (Task 26, 30, 31)
```bash
docker build -t accounts:1 .
docker images accounts | tee kube-images
docker tag accounts:1 cluster-registry:32000/accounts:1
docker push cluster-registry:32000/accounts:1

oc new-app postgresql-ephemeral        # agar baza hali yo'q bo'lsa
kubectl apply -f deploy/
kubectl get all -l app=accounts | tee kube-deploy-accounts

kubectl port-forward service/accounts 8080:8080 &
curl http://localhost:8080 | tee kube-app-output
```

## 7. Tekton CD pipeline (Task 32)
```bash
tkn hub install task git-clone     # odatda ClusterTask sifatida bor
tkn hub install task flake8
kubectl apply -f .tekton/pvc.yaml
kubectl apply -f .tekton/tasks.yaml
kubectl apply -f .tekton/pipeline.yaml

tkn pipeline start cd-pipeline \
  -p repo-url="https://github.com/<user>/<repo>.git" \
  -p branch=main \
  -p build-image=image-registry.openshift-image-registry.svc:5000/$SN_ICR_NAMESPACE/accounts:1 \
  -w name=pipeline-workspace,claimName=pipelinerun-pvc \
  -s pipeline \
  --showlog

tkn pipelinerun logs --last > pipelinerun.txt
```

## 8. Screenshotlar (16 ta)
Kanban doskasida story'ni kerakli ustunga o'tkazib, topshiriqdagi nom bilan saqlang:
planning-userstories-done, planning-productbacklog-done, planning-labels-done,
planning-kanban-done, rest-techdebt-done, read-accounts, list-accounts,
update-accounts, delete-accounts, sprint2-plan, ci-kanban-done,
security-kanban-done, sprint3-plan, kube-docker-done, kube-kubernetes-done,
cd-pipeline-done.

**Eslatma:** repo PUBLIC bo'lishi shart.
