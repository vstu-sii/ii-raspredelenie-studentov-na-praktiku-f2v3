# Протокол воспроизведения метрик: команда deep-logic

**Роль:** AI ENGINEER  
**Дата:** 10.12.2026  
**Рецензируемый проект:** AI Personal Chef (`vstu-sii/bachelor-2025-team-deep-logic`)

---

## 1. Заявленные метрики

Из `docs/ml_optimization.md` заявлены:
- VLM (prompt B): **F1 = 0.861**, **Excess Ratio = 0.000**
- LLM (prompt B): **Dietary OK = 83.9%**

## 2. Лог попытки запуска (воспроизведение)

Для запуска требуются: локальный Ollama с моделью `qwen2.5vl:3b` (GPU) и API-ключ Mistral для `mistral-small`.

Мои команды для проверки:
```bash
# 1. Проверка Ollama
curl http://localhost:11434/api/tags

# 2. Запуск инфраструктуры
docker compose up -d

# 3. Тестовый запрос к AI
curl -X POST http://localhost:8000/api/ai/recipes -d '{"ingredients": ["яйца", "молоко"]}'