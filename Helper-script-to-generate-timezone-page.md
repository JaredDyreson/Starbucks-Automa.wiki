```bash
#!/usr/bin/env zsh

# Generates a Markdown compliant document that shows the timzones available
# Run on Arch Linux, 06/18/2020 at 22:12

content="$(timedatectl list-timezones)"
timezones=($(awk -F'/' '{print $1}' <<< "$content" | uniq))

for element in ${timezones[@]}; do
        echo "# $element\n"
        grep "$element" <<< "$content" | sed 's/^.*\//\-\ /g' 
        printf "\n"
done | uniq > timezone_table.md
```