## Comandos útiles de Docker:

Listar todos los contenedores instalados:
```
docker ps -a
```
Listar todas las imágenes disponibles:
```
docker images -a
```


Parar todos los contenedores:
```
docker stop $(docker ps -a -q)
```

Reiniciar todos los contenedores:
```
docker restart $(docker ps -a -q)
```

Eliminar todos los contenedores parados:
```
docker rm $(docker ps -a -q)
```

Limpiar todos los archivos de los contenedores parados o sin uso:
```
docker system prune -a
```


ver las IP de todos los contenedores:

```
docker ps -q | xargs -n 1 docker inspect --format '{{ .Name }} {{range .NetworkSettings.Networks}} {{.IPAddress}}{{end}}' | sed 's#^/##';
```



