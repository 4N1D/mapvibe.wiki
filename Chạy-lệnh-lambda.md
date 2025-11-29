# Chạy migrations
aws lambda invoke --function-name mapvibe-db-migration-mvp --payload '{}' response.json && cat response.json

# Rollback
aws lambda invoke --function-name mapvibe-db-migration-mvp --payload '{"rollback": true}' response.json && cat response.json