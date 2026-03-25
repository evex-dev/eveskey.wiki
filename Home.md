![alt](https://cdn.discordapp.com/attachments/1485529489529376832/1486292649374781571/image.png?ex=69c4f965&is=69c3a7e5&hm=a592e4f19f67826f01638388d3e89872eee6882076615a608c2d132ab9b0ce8d)


.config/docker.envを以下の形式にすること。多分。他は本家と同じはず

```Yaml
# misskey settings
# MISSKEY_URL=https://example.tld/

# db settings
POSTGRES_PASSWORD=example-misskey-pass
# DATABASE_PASSWORD=${POSTGRES_PASSWORD}
POSTGRES_USER=example-misskey-user
# DATABASE_USER=${POSTGRES_USER}
POSTGRES_DB=misskey
# DATABASE_DB=${POSTGRES_DB}
DATABASE_URL="postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}"

EVEXACCOUNT_CLIENT_ID=
EVEXACCOUNT_CLIENT_SECRET=
```