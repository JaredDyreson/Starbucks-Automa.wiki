```bash
#!/usr/bin/env zsh

content="$(timedatectl list-timezones)"
timezones=($(echo "$content" | awk -F'/' '{print $1}' | uniq))

for element in ${timezones[@]}; do
        echo "# $element\n"
        grep "$element" <<< "$content" | sed 's/^.*\//\-\ /g' 
        printf "\n"
done | uniq > output.md
```