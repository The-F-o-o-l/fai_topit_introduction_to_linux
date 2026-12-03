# ОТЧЁТ ПО ПРАКТИЧЕСКОЙ РАБОТЕ №3

**Университет:** НИУ ИТМО  
**Дисциплина:** Введение в ОС Linux  
**Тема:** Подсистема безопасности Linux: пользователи, права, SSH, процессы  
**Выполнил:** Лебедев Владислав
**Проверил:** _ФИО преподавателя_  
**Стенд:** VirtualBox, Ubuntu 26.04.1 LTS (Resolute Raccoon), проброс порта `127.0.0.1:2221 -> 22`  
**Год:** 2026  

---

## Артефакты выполнения

### Часть 1. Стенд и подключение по паролю

#### Проверка службы SSH и прослушивания порта 22

```text
LISTEN 0      4096         0.0.0.0:22        0.0.0.0:*    users:(("sshd",pid=2162,fd=3),("systemd",pid=1,fd=100))
LISTEN 0      4096            [::]:22           [::]:*    users:(("sshd",pid=2162,fd=4),("systemd",pid=1,fd=101))
```

#### Эффективные параметры `sshd -T` (после настройки входа по паролю)

```text
logingracetime 30
maxauthtries 2
permitrootlogin yes
```

#### Активные SSH-сессии (`ss -tnp` и `w`)

Команда `ss -tnp | grep ssh` при одновременных подключениях:

```text
ESTAB 0      0          10.0.2.15:22       10.0.2.2:65487 users:(("sshd-session",pid=1587,fd=9),("sshd-session",pid=1504,fd=9))
ESTAB 0      0          10.0.2.15:22       10.0.2.2:64274 users:(("sshd-session",pid=2487,fd=9),("sshd-session",pid=2416,fd=9))
ESTAB 0      0          10.0.2.15:22       10.0.2.2:64260 users:(("sshd-session",pid=2388,fd=9),("sshd-session",pid=2308,fd=9))
```

*(Примечание: на данной версии Ubuntu `who` без `utmp` выводит пустой список; терминалы активных сессий `pts/0`, `tty1` отображаются через `w`.)*

#### Команды копирования файлов по `scp` (с хоста на ВМ и обратно)

```powershell
# С основного компьютера (Windows) на ВМ:
scp -P 2221 test_from_win.txt lva-1@127.0.0.1:~/

# С ВМ на основной компьютер:
scp -P 2221 lva-1@127.0.0.1:/etc/hostname .
```

---

### Часть 2. Пользователи и группы

#### Скрипт `script31`

```bash
#!/bin/bash

if [ "$EUID" -ne 0 ]; then
    echo "Ошибка: запустите скрипт от имени root (или через sudo)" >&2
    exit 1
fi

if [ "$#" -ne 2 ]; then
    echo "Использование: $0 <количество> <начальный_номер>" >&2
    exit 1
fi

count=$1
start=$2

for (( i=start; i<start+count; i++ )); do
    username="u$i"
    password="DerParol$i"

    if id "$username" >/dev/null 2>&1; then
        echo "Пользователь $username уже существует, пропускаем"
    else
        useradd -m -s /bin/bash "$username"
        echo "$username:$password" | chpasswd
        echo "Создан пользователь $username"
    fi
done
```

#### Вывод `id u1 u2`

```text
uid=1002(u1) gid=1002(u1) groups=1002(u1),1007(project)
uid=1003(u2) gid=1003(u2) groups=1003(u2),1007(project)
```

#### Фрагменты `/etc/passwd` и `/etc/group` (через `getent`)

```text
$ getent passwd u1 u2 u3 u4 u5
u1:x:1002:1002::/home/u1:/bin/bash
u2:x:1003:1003::/home/u2:/bin/bash
u3:x:1004:1004::/home/u3:/bin/bash
u4:x:1005:1005::/home/u4:/bin/bash
u5:x:1006:1006::/home/u5:/bin/bash

$ getent group project
project:x:1007:u1,u2
```

**Назначение полей `/etc/passwd` (на примере `u1:x:1002:1002::/home/u1:/bin/bash`):**
1. `u1` - имя учётной записи (логин).
2. `x` - указание на то, что хеш пароля хранится в `/etc/shadow`.
3. `1002` - UID (идентификатор пользователя).
4. `1002` - GID (идентификатор основной группы).
5. *(пусто)* - поле GECOS (комментарий, ФИО и прочая справочная информация).
6. `/home/u1` - путь к домашнему каталогу.
7. `/bin/bash` - командная оболочка по умолчанию.

*Проверка обновления групп в открытой сессии:* после добавления `u3` в группу `project` в уже открытой сессии `id` не показал новую группу, так как список групп процесса загружается ядром однократно при входе в систему. После перелогина группа `project` появилась.

---

### Часть 3. Права на файлы и каталоги

#### Права и владельцы созданных каталогов и файлов

```text
$ ls -ld /DATA /DATA/sec1 /DATA/sec2 /DATA/sec3
drwxrwsr-x 5 root project   4096 Nov 28 19:09 /DATA
drwxrwsrwt 2 root project   4096 Nov 28 18:59 /DATA/sec1
drwxr-s--- 2 u1   sec2_read 4096 Nov 28 19:05 /DATA/sec2
drwxr-sr-x 2 root project   4096 Nov 28 19:10 /DATA/sec3

$ ls -l /DATA/sec1 /DATA/sec2 /DATA/sec3
/DATA/sec1:
total 0
-rw-r--r-- 1 u3 project 0 Nov 28 18:59 u3_doc

/DATA/sec2:
total 4
-rw-r--r-- 1 u1 sec2_read 14 Nov 28 19:14 secret.txt

/DATA/sec3:
total 284
-rwsr-xr-x 1 u1 u1 289616 Nov 28 19:10 nano
```

**Краткое пояснение настроек:**
- `/DATA` (`2775`, `root:project`): участники группы `project` имеют `rwx` (могут создавать, менять и удалять файлы), остальные `r-x` (только чтение).
- `/DATA/sec1` (`3777` / sticky bit `+t`): писать могут все, но удалить или переименовать файл может только его владелец (`u3` получил `Operation not permitted` при попытке удалить файл `u1`).
- `/DATA/sec2` (`2750`, `u1:sec2_read`): владелец `u1` имеет `rwx`, группа `sec2_read` (`u4`, `u5`) - `r-x` (только чтение), остальные - `---` (нет доступа даже к просмотру).
- `/DATA/sec3/nano` (`4755`, `u1:u1`, бит `suid`): любой пользователь (проверено под `u3`), запуская эту копию `nano`, получает эффективные права `u1` и может редактировать `/DATA/sec2/secret.txt`.

---

### Часть 4. Аутентификация по ключам SSH

#### Права на `~/.ssh` и `authorized_keys`

```text
drwx------ 2 lva-1 lva-1 4096 Nov 28 19:41 /home/lva-1/.ssh
-rw------- 1 lva-1 lva-1  104 Nov 28 19:41 /home/lva-1/.ssh/authorized_keys
```

*(Каталог `.ssh` имеет права `700`, файл `authorized_keys` - `600`, чтобы другие пользователи не могли читать или подменить ключи; при слишком широких правах `sshd` отклоняет аутентификацию по ключу.)*

#### Изменённые параметры `sshd` (`sshd -T`)

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
authorizedkeysfile .ssh/authorized_keys
```

#### Команды `ssh` и `scp` с ключом и проверки ограничений

```powershell
# Успешный вход по ключу (запрашивается парольная фраза ключа):
ssh -p 2221 lva-1@127.0.0.1

# Отклонённый вход под root (Permission denied (publickey)):
ssh -p 2221 root@127.0.0.1

# Отклонённый вход по паролю (Permission denied (publickey)):
ssh -p 2221 -o PubkeyAuthentication=no lva-1@127.0.0.1

# Копирование script31 с ВМ на Windows по ключу:
scp -P 2221 -i $HOME\.ssh\id_ed25519 vboxuser@127.0.0.1:/home/vboxuser/script31 .
```

---

### Часть 5. `su`, `sudo`, процессы и фоновый запуск

#### Правило `/etc/sudoers.d/u1`

```text
$ ls -l /etc/sudoers.d/u1
-r--r----- 1 root root 73 Nov 28 21:09 /etc/sudoers.d/u1

$ cat /etc/sudoers.d/u1
u1 ALL=(root) /usr/bin/passwd *, !/usr/bin/passwd root, !/usr/bin/passwd ""
```

#### Проверка ограничений `sudo` для `u1`

- `sudo /usr/bin/passwd u2` - выполнено успешно (`password updated successfully`).
- `sudo /usr/bin/passwd root` и `sudo ls /root` - отклонены:

```text
sudo: I'm sorry u1. I'm afraid I can't do that
sudo: I'm sorry u1. I'm afraid I can't do that
```

- Попытка обхода через `sudo /usr/bin/passwd -- root` - команда была пропущена `sudo` и запросила новый пароль для `root` (прервано `Ctrl+C`).

#### Цепочка процессов `PID -> PPID` до `PID 1`

```text
Текущий bash PID=6126, PPID=6125
systemd(1)---sshd(4580)---sshd-session(6042)---sshd-session(6089)---bash(6090)---sudo(6122)---sudo(6125)---bash(6126)-+-pstree(6640)
                                                                                                                      `-tee(6641)
```

```text
    PID    PPID USER     STAT CMD
   4580       1 root     Ss   sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
   5780    4580 root     Ss   sshd-session: lva-1 [priv]
   5858    5780 lva-1    S    sshd-session: lva-1@pts/1
   6042    4580 root     Ss   sshd-session: lva-1 [priv]
   6089    6042 lva-1    S    sshd-session: lva-1@pts/0
   6126    6125 root     S    -bash
   6647    6126 root     R+   ps -eo pid,ppid,user,stat,cmd
```

*Цепочка:* `bash(6126)` <- `sudo(6125)` <- `sudo(6122)` <- `bash(6090)` <- `sshd-session(6089)` <- `sshd-session(6042)` <- `sshd(4580)` <- `systemd(1)`.

#### Скрипт `script32`

```bash
#!/bin/bash

while true; do
    echo "$(date '+%F %T') PID=$$ PPID=$PPID" >> ~/script32.log
    sleep 2
done
```

#### Результаты эксперимента с `SIGHUP` (без `nohup` и с `nohup`)

1. **Запуск в фоне через `./script32 &` (без `nohup`, с `shopt -s huponexit`) и выход (`exit`):**
   После закрытия SSH-сессии команда `ps -eo pid,ppid,user,stat,cmd | grep "[s]cript32"` ничего не вернула - процесс `PID=7252` получил `SIGHUP` и завершился. Запись в `~/script32.log` остановилась на последней строке до закрытия сессии:

```text
2026-11-28 23:31:33 PID=7252 PPID=5859
2026-11-28 23:31:35 PID=7252 PPID=5859
2026-11-28 23:31:38 PID=7252 PPID=5859
```

2. **Запуск через `nohup ./script32 &` и выход (`exit`):**
   После закрытия SSH-сессии процесс `PID=7611` остался активным и продолжил дописывать строки в лог, а его `PPID` в `ps` изменился с `7573` (завершившийся `bash`) на `1` (`systemd`):

```text
   7611       1 lva-1    S    /bin/bash ./script32
2026-11-28 23:33:59 PID=7611 PPID=7573
2026-11-28 23:34:02 PID=7611 PPID=7573
2026-11-28 23:34:04 PID=7611 PPID=7573
2026-11-28 23:34:06 PID=7611 PPID=7573
2026-11-28 23:34:08 PID=7611 PPID=7573
```

После проверки процесс был завершён командой `pkill -f script32`.

---

### Часть 6. Доработка скрипта инвентаризации (`script_passport_v3.sh`)

#### Код `script_passport_v3.sh`

```bash
#!/bin/bash

Tmp_dir="$HOME/PASSPORT/tmp"
Report_file="$HOME/PASSPORT/inventory.txt"
Log_file="$HOME/PASSPORT/log/report.log"
Run_mode=""
SUDO=""

pars_args() {
    while [ $# -gt 0 ]; do
        case "$1" in
            -o|--output)
                if [ $# -lt 2 ]; then
                    die "Ключу $1 нужен аргумент (путь к файлу)"
                fi
                Report_file="$2"
                shift 2
                ;;
            -h|--help)
                usage
                exit 0
                ;;
            *)
                usage >&2
                die "Неверно введён аргумент: $1"
                ;;
        esac
    done
}

die() {
    echo "Error: $1" >&2
    exit "${2:-1}"
}

usage() {
    cat <<EOF
Использование: $0 [-o ФАЙЛ] [-h]
  -o ФАЙЛ   куда записать отчёт (по умолчанию: $Report_file)
  -h        показать эту справку
Скрипт нужно запускать от root или от пользователя из группы sudo:
для чтения /etc/shadow, chage -l, dmidecode и sshd -T нужны права администратора.
EOF
}

check_privileges() {
    if [ "$EUID" -eq 0 ]; then
        if [ -n "$SUDO_USER" ]; then
            Run_mode="sudo: $SUDO_USER"
        else
            Run_mode="root"
        fi
    elif id -nG | grep -qwE 'sudo|wheel' && sudo -v; then
        Run_mode="sudo: $(whoami)"
        SUDO="sudo"
    else
        die "Скрипт запущен не от root и не от пользователя из группы sudo!" 1
    fi
}

check_tool() {
    if [ $# -ne 1 ]; then
        echo "Введите только название утилиты" >&2
        return 1
    fi
    local tool="$1"
    if command -v "$tool" >/dev/null 2>&1; then
        return 0
    fi
    local package
    package=$(apt-cache pkgnames "$tool" 2>/dev/null | grep -Fx "$tool" | head -n 1)
    if [ -z "$package" ]; then
        package="$tool (имя пакета может отличаться)"
    fi
    echo "Утилита '$tool' не найдена. Установите пакет: sudo apt install $package" >&2
    return 1
}

prepare() {
    mkdir -p "$HOME/PASSPORT/log" "$Tmp_dir" "$(dirname "$Report_file")"
    {
        echo "Отчёт инвентаризации и аудита безопасности (формат v3)"
        echo "Режим запуска: $Run_mode"
        echo ""
    } > "$Report_file" || die "Не могу создать $Report_file"
}

collect_host() {
    local tmp="$Tmp_dir/Host.tmp"
    date > "$tmp"
    hostname >> "$tmp"
}

collect_user() {
    local tmp="$Tmp_dir/User.tmp"
    whoami > "$tmp"
    w >> "$tmp"
}

collect_dir() {
    local tmp="$Tmp_dir/Dir.tmp"
    pwd > "$tmp"
    ls -la >> "$tmp"
}

collect_kernel() {
    local tmp="$Tmp_dir/Kernel.tmp"
    hostnamectl | grep -iE "kernel|architecture" > "$tmp"
}

collect_os() {
    local tmp="$Tmp_dir/OS.tmp"
    grep -iwE "pretty_name|version" /etc/os-release > "$tmp"
}

collect_cpu() {
    local tmp="$Tmp_dir/Cpu.tmp"
    {
        lscpu | grep "Model name"
        lscpu | grep "^CPU(s)"
        lscpu | grep -i cache
        grep -m1 "cpu MHz" /proc/cpuinfo
    } > "$tmp"
}

collect_mem() {
    local tmp="$Tmp_dir/Mem.tmp"
    free -h | grep -E "Mem" | awk '{print $1, $2}' > "$tmp"
}

collect_board() {
    local tmp="$Tmp_dir/Board.tmp"
    if check_tool dmidecode; then
        $SUDO dmidecode -t baseboard 2>/dev/null | grep "Product Name" > "$tmp"
    else
        echo "нет данных" > "$tmp"
    fi
}

collect_bios() {
    local tmp="$Tmp_dir/Bios.tmp"
    if check_tool dmidecode; then
        $SUDO dmidecode -t bios 2>/dev/null | grep -iE "version|release" > "$tmp"
    else
        echo "нет данных" > "$tmp"
    fi
}

collect_pci() {
    local tmp="$Tmp_dir/Pci.tmp"
    if check_tool lspci; then
        lspci > "$tmp"
    else
        echo "нет данных" > "$tmp"
    fi
}

collect_users() {
    local tmp="$Tmp_dir/Users.tmp"
    local lastlog_2 login pwd_change
    : > "$tmp"
    if check_tool lastlog2; then
        lastlog_2="установлена"
    else
        lastlog_2="не установлена"
    fi
    while IFS=: read -r name uid; do
        login=""
        if [ "$lastlog_2" = "установлена" ]; then
            login=$(LC_ALL=C lastlog2 -u "$name" 2>/dev/null | tail -n +2 | awk '{$1=""; sub(/^ +/, ""); print}')
        fi
        if [ -z "$login" ] && command -v lslogins >/dev/null 2>&1; then
            login=$(LC_ALL=C lslogins -l "$name" -o LAST-LOGIN --noheadings 2>/dev/null | xargs)
        fi
        [ -z "$login" ] && login="нет данных"
        pwd_change=$($SUDO env LC_ALL=C chage -l "$name" 2>/dev/null | grep "Last password change" | cut -d: -f2 | sed 's/^ *//')
        [ -z "$pwd_change" ] && pwd_change="нет данных"
        {
            echo "Имя: $name"
            echo "UID: $uid"
            echo "Группы: $(id -nG "$name" 2>/dev/null)"
            echo "Последний вход: $login"
            echo "Утилита lastlog2: $lastlog_2"
            echo "Последняя смена пароля: $pwd_change"
            echo "-------------------------------------------------------------"
        } >> "$tmp"
    done < <(getent passwd | awk -F: '$3==0 || ($3 >= 1000 && $3 < 60000) {print $1 ":" $3}')
}

collect_sshd() {
    local tmp1="$Tmp_dir/sshd.tmp" tmp2="$Tmp_dir/sshd_status.tmp"
    local param
    : > "$tmp1"
    : > "$tmp2"
    if ! check_tool sshd; then
        echo "нет данных" > "$tmp1"
        echo "нет данных" > "$tmp2"
        return
    fi
    $SUDO sshd -T 2>/dev/null | grep -Ei '^(permitrootlogin|port|logingracetime|maxauthtries|passwordauthentication|pubkeyauthentication) ' > "$tmp1"
    for param in permitrootlogin port logingracetime maxauthtries passwordauthentication pubkeyauthentication; do
        if $SUDO grep -qEi "^[[:space:]]*${param}([[:space:]=]|$)" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf 2>/dev/null; then
            echo "$param - прописан в конфигурации" >> "$tmp2"
        else
            echo "$param - по умолчанию" >> "$tmp2"
        fi
    done
}

collect_top5() {
    local tmp="$Tmp_dir/top5.tmp"
    ps -eo pid,ppid,user,%mem,comm --sort=-%mem 2>/dev/null | head -n 6 > "$tmp"
}

collect_suspicious() {
    local tmp_uid="$Tmp_dir/susp_uid0.tmp" tmp_shadow="$Tmp_dir/susp_shadow.tmp"
    local uid0 empty_shadow
    uid0=$(getent passwd | awk -F: '$3 == 0 && $1 != "root" {print $1}')
    empty_shadow=$($SUDO awk -F: '$2 == "" {print $1}' /etc/shadow 2>/dev/null)
    echo "${uid0:-не найдено}" > "$tmp_uid"
    echo "${empty_shadow:-не найдено}" > "$tmp_shadow"
}

collect_suid() {
    local tmp="$Tmp_dir/suid.tmp"
    find -H /usr/bin /usr/sbin -type f -perm -4000 -exec ls -ld {} \; 2>/dev/null > "$tmp"
}

collect_all() {
    collect_host
    collect_user
    collect_dir
    collect_kernel
    collect_os
    collect_cpu
    collect_mem
    collect_board
    collect_bios
    collect_pci
    collect_users
    collect_sshd
    collect_top5
    collect_suspicious
    collect_suid
}

write_section() {
    local title="$1" tmp_file="$2"
    {
        echo "==========Info about ${title}=========="
        if [ -s "$tmp_file" ]; then
            cat "$tmp_file"
        else
            echo "нет данных"
        fi
        echo ""
    } >> "$Report_file"
}

report_all() {
    write_section "Host" "$Tmp_dir/Host.tmp"
    write_section "User" "$Tmp_dir/User.tmp"
    write_section "Directory" "$Tmp_dir/Dir.tmp"
    write_section "Kernel" "$Tmp_dir/Kernel.tmp"
    write_section "OS" "$Tmp_dir/OS.tmp"
    write_section "CPU" "$Tmp_dir/Cpu.tmp"
    write_section "Memory" "$Tmp_dir/Mem.tmp"
    write_section "Motherboard" "$Tmp_dir/Board.tmp"
    write_section "BIOS" "$Tmp_dir/Bios.tmp"
    write_section "Bus PCI" "$Tmp_dir/Pci.tmp"
    write_section "Users" "$Tmp_dir/Users.tmp"
    write_section "SSHD (значения)" "$Tmp_dir/sshd.tmp"
    write_section "SSHD (источник)" "$Tmp_dir/sshd_status.tmp"
    write_section "Top-5 process" "$Tmp_dir/top5.tmp"
    write_section "Пользователи с UID 0, кроме root" "$Tmp_dir/susp_uid0.tmp"
    write_section "Пользователи с пустым паролем (/etc/shadow)" "$Tmp_dir/susp_shadow.tmp"
    write_section "Файлы с suid" "$Tmp_dir/suid.tmp"
    cat "$Report_file"
}

log_run() {
    echo "Script was running $(date '+%Y-%m-%d %H:%M:%S'), report version: v3, run mode: $Run_mode, report file: $Report_file" >> "$Log_file"
    cat "$Log_file"
}

cleanup() {
    find "$Tmp_dir" -type f -name "*.tmp" -delete 2>/dev/null
    rmdir "$Tmp_dir" 2>/dev/null
}

main() {
    pars_args "$@"
    check_privileges
    prepare
    collect_all
    report_all
    log_run
}

trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
main "$@"
```

#### Сгенерированный отчёт `PASSPORT/inventory.txt`

```text
Отчёт инвентаризации и аудита безопасности (формат v3)
Режим запуска: sudo: lva-1

==========Info about Host==========
Sun Nov 29 04:08:03 AM UTC 2026
cons

==========Info about User==========
root
 04:08:03 up 14:15,  2 users,  load average: 0.07, 0.06, 0.02
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU  WHAT
lva-1    pts/0    10.0.2.2         21:43    3.00s  0.99s  0.93s sudo -i
vboxuser tty1     -                Sat13   14:11m  0.17s  0.17s -bash

==========Info about Directory==========
/root
total 116
drwx------  9 root root 4096 Nov 28 23:43 .
drwxr-xr-x 21 root root 4096 Nov 28 18:51 ..
-rw-------  1 root root 7604 Nov 28 21:42 .bash_history
-rw-r--r--  1 root root 3173 Oct 13 12:10 .bashrc
-rw-r--r--  1 root root 3173 Oct 13 11:55 .bashrc.save
drwx------  2 root root 4096 Nov 22 18:00 .cache
drwx------  3 root root 4096 Nov 28 21:54 .config
-rw-------  1 root root   20 Oct 13 10:49 .lesshst
drwx------  2 root root 4096 Oct 17 16:36 .links2
drwx------  3 root root 4096 Sep 21 12:39 .local
-rw-r--r--  1 root root  132 Apr 20  2026 .profile
drwx------  2 root root 4096 Nov 28 19:36 .ssh
-rw-------  1 root root  556 Oct 17 16:36 .viminfo
drwxr-xr-x  4 root root 4096 Nov 29 04:05 PASSPORT
-rwxr-xr-x  1 root root  189 Oct 17 16:05 script221
-rwxr-xr-x  1 root root  198 Oct 17 16:04 script222
-rwxr-xr-x  1 root root  233 Oct 17 16:04 script223
-rwxr-xr-x  1 root root  221 Oct 17 16:14 script224
-rwxr-xr-x  1 root root  452 Oct 17 16:35 script225
-rwxr-xr-x  1 root root  207 Oct 17 16:55 script226
-rwxr-xr-x  1 root root  396 Nov  3 09:14 script23
-rwxr-xr-x  1 root root  103 Nov 28 23:19 script32
-rw-r--r--  1 root root 1014 Nov 28 23:20 script32.log
-rwxr-xr-x  1 root root  628 Sep 22 14:00 script_passport.sh
-rwxr-xr-x  1 root root 1911 Nov  4 06:22 script_passport_v2.sh
drwx------  3 root root 4096 Sep 13 16:34 snap
-r-xr-xr-x  1 root root 7037 Sep 13 16:33 vboxpostinstall.sh

==========Info about Kernel==========
          Kernel: Linux 7.0.0-31-generic
    Architecture: x86-64

==========Info about OS==========
PRETTY_NAME="Ubuntu 26.04.1 LTS"
VERSION="26.04.1 LTS (Resolute Raccoon)"

==========Info about CPU==========
Model name:                              Intel(R) Core(TM) Ultra 9 386H
CPU(s):                                  1
L1d cache:                               48 KiB (1 instance)
L1i cache:                               64 KiB (1 instance)
L2 cache:                                3 MiB (1 instance)
L3 cache:                                18 MiB (1 instance)
cpu MHz		: 3801.600

==========Info about Memory==========
Mem: 1.6Gi

==========Info about Motherboard==========
	Product Name: VirtualBox

==========Info about BIOS==========
	Version: VirtualBox
	Release Date: 12/01/2006

==========Info about Bus PCI==========
00:00.0 Host bridge: Intel Corporation 440FX - 82441FX PMC [Natoma] (rev 02)
00:01.0 ISA bridge: Intel Corporation 82371SB PIIX3 ISA [Natoma/Triton II]
00:01.1 IDE interface: Intel Corporation 82371AB/EB/MB PIIX4 IDE (rev 01)
00:02.0 VGA compatible controller: VMware SVGA II Adapter
00:03.0 Ethernet controller: Intel Corporation 82540EM Gigabit Ethernet Controller (rev 02)
00:04.0 System peripheral: InnoTek Systemberatung GmbH VirtualBox Guest Service
00:05.0 Multimedia audio controller: Intel Corporation 82801AA AC'97 Audio Controller (rev 01)
00:06.0 USB controller: Apple Inc. KeyLargo/Intrepid USB
00:07.0 Bridge: Intel Corporation 82371AB/EB/MB PIIX4 ACPI (rev 08)
00:0b.0 USB controller: Intel Corporation 82801FB/FBM/FR/FW/FRW (ICH6 Family) USB2 EHCI Controller
00:0d.0 SATA controller: Intel Corporation 82801HM/HEM (ICH8M/ICH8M-E) SATA Controller [AHCI mode] (rev 02)

==========Info about Users==========
Имя: root
UID: 0
Группы: root
Последний вход: Nov28/15:16
Утилита lastlog2: не установлена
Последняя смена пароля: Nov 28, 2026
-------------------------------------------------------------
Имя: vboxuser
UID: 1000
Группы: vboxuser adm cdrom sudo dip plugdev users lxd
Последний вход: Nov28/20:17
Утилита lastlog2: не установлена
Последняя смена пароля: Sep 13, 2026
-------------------------------------------------------------
Имя: lva-1
UID: 1001
Группы: lva-1 sudo users
Последний вход: Nov28/23:33
Утилита lastlog2: не установлена
Последняя смена пароля: Nov 22, 2026
-------------------------------------------------------------
Имя: u1
UID: 1002
Группы: u1 project
Последний вход: нет данных
Утилита lastlog2: не установлена
Последняя смена пароля: Nov 28, 2026
-------------------------------------------------------------
Имя: u2
UID: 1003
Группы: u2 project
Последний вход: нет данных
Утилита lastlog2: не установлена
Последняя смена пароля: Nov 28, 2026
-------------------------------------------------------------
Имя: u3
UID: 1004
Группы: u3
Последний вход: Nov28/18:46
Утилита lastlog2: не установлена
Последняя смена пароля: Nov 28, 2026
-------------------------------------------------------------
Имя: u4
UID: 1005
Группы: u4 sec2_read
Последний вход: нет данных
Утилита lastlog2: не установлена
Последняя смена пароля: Nov 28, 2026
-------------------------------------------------------------
Имя: u5
UID: 1006
Группы: u5 sec2_read
Последний вход: нет данных
Утилита lastlog2: не установлена
Последняя смена пароля: Nov 28, 2026
-------------------------------------------------------------

==========Info about SSHD (значения)==========
port 22
logingracetime 30
maxauthtries 2
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no

==========Info about SSHD (источник)==========
permitrootlogin - прописан в конфигурации
port - по умолчанию
logingracetime - прописан в конфигурации
maxauthtries - прописан в конфигурации
passwordauthentication - прописан в конфигурации
pubkeyauthentication - прописан в конфигурации

==========Info about Top-5 process==========
    PID    PPID USER     %MEM COMMAND
   2041       1 root      2.8 fwupd
   6820       1 root      2.4 snapd
    908       1 root      1.9 unattended-upgr
    825       1 root      1.7 networkd-dispat
      1       0 root      0.9 systemd

==========Info about Пользователи с UID 0, кроме root==========
не найдено

==========Info about Пользователи с пустым паролем (/etc/shadow)==========
не найдено

==========Info about Файлы с suid==========
-rwsr-xr-x 1 root root 55760 Aug 19 14:23 /usr/bin/su
-rwsr-xr-x 1 root root 72840 Feb  2  2026 /usr/bin/chfn
-rwsr-xr-x 1 root root 76328 Feb  2  2026 /usr/bin/gpasswd
-rwsr-xr-x 1 root root 48936 Feb  2  2026 /usr/bin/chsh
-rwsr-xr-x 1 root root 18904 Aug 19 14:23 /usr/bin/newgrp
-rwsr-xr-x 1 root root 51664 Aug 19 14:23 /usr/bin/mount
-rwsr-xr-x 1 root root 167000 Jul 11 15:55 /usr/bin/ntfs-3g
-rwsr-xr-x 1 root root 93640 Feb  2  2026 /usr/bin/passwd
-rwsr-xr-x 1 root root 39376 Mar 21  2026 /usr/bin/fusermount3
-rwsr-xr-x 1 root root 39376 Aug 19 14:23 /usr/bin/umount
-rwsr-xr-x 1 root root 282080 Mar 13  2026 /usr/bin/sudo.ws
```

#### Содержимое лога `PASSPORT/log/report.log`

```text
script use date: Tue Sep 22 01:55:08 PM UTC 2026
script use date: Tue Sep 22 01:55:08 PM UTC 2026
script use date: Tue Sep 22 01:55:33 PM UTC 2026
script use date: Tue Sep 22 01:59:10 PM UTC 2026
script use date: Wed Nov  4 05:43:41 AM UTC 2026
script use date: Wed Nov  4 06:17:34 AM UTC 2026
script use date: Wed Nov  4 06:19:37 AM UTC 2026
script use date: Wed Nov  4 06:22:53 AM UTC 2026
Script was running 2026-11-29 04:05:23, report version: v3, run mode: sudo: lva-1, report file: /root/PASSPORT/inventory.txt
Script was running 2026-11-29 04:08:06, report version: v3, run mode: sudo: lva-1, report file: /root/PASSPORT/inventory.txt
```

*(Также проверены запуск от пользователя из группы `sudo` (`lva-1`) - отчёт сформирован с запросом пароля `sudo`, и запуск от пользователя без прав (`u4`) - скрипт завершился с сообщением об ошибке и кодом возврата `1`.)*

---

## Ответы на контрольные вопросы и задания

### 1. Зачем при создании SSH-ключа предлагается задать парольную фразу и от какой угрозы она защищает?
Парольная фраза (passphrase) используется для шифрования файла закрытого ключа (`id_ed25519`) на локальном компьютере. Она защищает от компрометации файла закрытого ключа (например, при краже ноутбука, копировании файла с диска или утечке резервной копии): даже получив файл закрытого ключа, злоумышленник не сможет его расшифровать и войти на сервер без знания парольной фразы.

### 2. Зачем при первом подключении по SSH клиент показывает отпечаток ключа сервера и просит подтвердить его? Что произойдёт, если отпечаток изменится?
Отпечаток (fingerprint) - это короткий хеш открытого ключа SSH-сервера. При первом подключении клиент ещё не доверяет серверу, поэтому просит пользователя подтвердить подлинность узла и сохраняет ключ сервера в `~/.ssh/known_hosts`. Это защищает от подмены сервера и атаки «человек посередине» (MITM). Если при следующих подключениях ключ сервера изменится, SSH-клиент выдаст предупреждение (`WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`) и заблокирует соединение, пока пользователь не проверит причину и при необходимости не обновит запись в `known_hosts`.

### 3. Если у двух пользователей одинаковые пароли, можно ли понять это по `/etc/shadow`? Почему?
Нет, понять нельзя. Перед вычислением хеша к паролю добавляется случайная строка - «соль» (salt), которая генерируется отдельно для каждой записи и сохраняется в том же поле `/etc/shadow`. Из-за разной соли одинаковые пароли дают совершенно разные хеши, что также защищает от атак по заранее вычисленным таблицам (rainbow tables).

### 4. Таблица атрибутов прав доступа

| Атрибут | Сокращённое название | Значение для файла | Значение для каталога |
| :--- | :--- | :--- | :--- |
| `r` (`4`) | read (чтение) | Разрешает читать содержимое файла | Разрешает получить список имён файлов внутри каталога (`ls`) |
| `w` (`2`) | write (запись) | Разрешает изменять содержимое файла | Разрешает создавать, переименовывать и удалять файлы в каталоге (работает вместе с `x`) |
| `x` (`1`) | execute (выполнение) | Разрешает запускать файл как программу или скрипт | Разрешает переходить в каталог (`cd`), обращаться к файлам по имени и читать их атрибуты |
| `suid` (`4000`) | Set User ID (`s`/`S` у владельца) | При запуске исполняемого файла процесс получает права его владельца, а не запустившего пользователя | В Linux обычно не используется (игнорируется ядром) |
| `sgid` (`2000`) | Set Group ID (`s`/`S` у группы) | При запуске исполняемого файла процесс получает права группы-владельца файла | Новые файлы и подкаталоги внутри наследуют группу-владельца каталога |
| `sticky bit` (`1000`) | Restricted deletion (`t`/`T` у остальных) | В современных системах Linux на обычных файлах не применяется | Разрешает удалять и переименовывать файлы в каталоге только их владельцу, владельцу каталога и `root` |

### 5. Почему для удаления файла нужны права на каталог, а не на файл? Какие изменения вносит установка `sticky bit` на каталог?
В файловой системе Linux каталог хранит список записей вида «имя файла -> номер inode». Удаление файла (`rm`) убирает ссылку на файл именно из таблицы каталога, то есть изменяет сам каталог, а не содержимое файла. Поэтому для удаления нужны права `w` и `x` на каталог (даже если на сам файл прав записи нет). Установка `sticky bit` (`+t`) на каталог ограничивает это правило: удалять и переименовывать файлы внутри каталога могут только владелец самого файла, владелец каталога и `root` (как в `/tmp` или `/DATA/sec1`).

### 6. Команда `setfacl` и решение задания 3 из Части 3 с помощью ACL
Выдать конкретному пользователю (например, `u3`) все права на файл, не меняя владельца и не добавляя его в группы:
```bash
setfacl -m u:u3:rwx /path/to/file
```

Решение задания 3 из Части 3 (`/DATA/sec2`: `u1` - чтение/запись/удаление, `u4` и `u5` - только чтение, остальные - без доступа) без создания дополнительной группы:
```bash
mkdir /DATA/sec2
chown u1:u1 /DATA/sec2
chmod 700 /DATA/sec2
setfacl -m u:u4:rx,u:u5:rx /DATA/sec2
setfacl -d -m u:u4:rx,u:u5:rx /DATA/sec2
```
Флаг `-d` задаёт ACL по умолчанию (default ACL), чтобы вновь создаваемые в каталоге файлы и подкаталоги также наследовали доступ на чтение для `u4` и `u5`.

### 7. Чем различаются `su`, `su -` и `sudo`? Почему в Debian для повседневной работы рекомендуют `sudo`, а не пароль `root`?
- `su` переключает текущего пользователя на другого (по умолчанию `root`) по **паролю целевого пользователя**, но оставляет текущий рабочий каталог и значительную часть переменных окружения прежней сессии.
- `su -` запускает полноценную оболочку входа (login shell) целевого пользователя: переходит в его домашний каталог и полностью загружает его окружение (`HOME`, `PATH` и др.).
- `sudo` выполняет одну конкретную команду от имени `root` (или другого указанного пользователя) и проверяет **пароль самого вызывающего пользователя** и его права в `/etc/sudoers`.

Для повседневной работы рекомендуют `sudo`, потому что:
- не нужно раздавать общий пароль `root`;
- можно гибко ограничить список разрешённых команд (принцип наименьших привилегий);
- снижается риск случайно выполнить разрушительную команду в постоянно открытой `root`-оболочке;
- все вызовы `sudo` логируются с указанием конкретного пользователя.

### 8. Удалось ли обойти ограничение `sudo` из Части 5? Почему правила с подстановочными знаками в `sudoers` считаются опасными?
Да, ограничение удалось обойти командой `sudo /usr/bin/passwd -- root`. Двойной дефис `--` обозначает для утилиты `passwd` конец списка опций и передаёт `root` как целевого пользователя, при этом командная строка `/usr/bin/passwd -- root` не совпадает буквально с запретом `!/usr/bin/passwd root` и проходит по шаблону `/usr/bin/passwd *`.

Правила с подстановочными знаками (`*`) опасны тем, что `*` совпадает с произвольным набором символов, включая дополнительные флаги, пути и пробелы. Это позволяет обходить запреты с `!` и передавать программе неожиданные аргументы, что часто ведёт к повышению привилегий.

### 9. Чем отличается `SIGTERM` от `SIGKILL`? Какой из них процесс может перехватить?
- `SIGTERM` (сигнал `15`, отправляется по умолчанию командой `kill PID`) - просьба корректно завершить работу. Процесс **может перехватить** его (или проигнорировать), чтобы сохранить состояние, закрыть открытые файлы и корректно освободить ресурсы.
- `SIGKILL` (сигнал `9`, `kill -9 PID`) - принудительное немедленное уничтожение процесса на уровне ядра. Перехватить, обработать или заблокировать `SIGKILL` процесс не может.

### 10. Что происходит с процессом, запущенным через `&`, при закрытии SSH-сессии, и почему `nohup` меняет это поведение? Почему у процесса с `nohup` `PPID` стал другим?
При закрытии SSH-сессии командная оболочка завершается и отправляет своим фоновым заданиям сигнал `SIGHUP` (hangup), действие которого по умолчанию - завершение процесса. Утилита `nohup` запускает программу с игнорированием сигнала `SIGHUP` (и перенаправлением вывода в `nohup.out`), поэтому процесс переживает закрытие терминала. Поскольку родительская оболочка (`bash`) завершилась, процесс становится «сиротой», и ядро передаёт его («усыновляет») корневому процессу `systemd` с `PID 1`, поэтому `PPID` процесса становится равен `1`.

### 11. Что такое зомби-процесс? Можно ли его убить командой `kill -9` и почему?
Зомби-процесс (состояние `Z`) - это уже завершившийся процесс, который освободил память и ресурсы, но его запись сохраняется в таблице процессов ядра, пока родительский процесс не считает код возврата (вызовом `wait`). Убить зомби-процесс командой `kill -9` **нельзя**, так как процесс уже мёртв и не выполняется (ему невозможно доставить сигнал). Чтобы убрать зомби, нужно, чтобы его родитель прочитал статус завершения, либо завершить самого родителя (`PPID`), после чего запись подберёт и очистит `PID 1` (`systemd`).

### 12. Чем отличается вывод `sshd -T` от строк, найденных в `sshd_config` через `grep`? Приведите пример параметра, у которого они различаются.
`grep` по `/etc/ssh/sshd_config` ищет только явные текстовые совпадения в одном файле: он не показывает значения по умолчанию, может захватывать закомментированные строки и не учитывает приоритет вложенных файлов из `/etc/ssh/sshd_config.d/` (где для `sshd` действует первое найденное значение). Команда `sshd -T` выводит итоговые **эффективные** параметры, с которыми реально работает демон `sshd`.

Пример из работы: параметр `Port` в `/etc/ssh/sshd_config` закомментирован (`#Port 22`), поэтому поиск активных директив через `grep` его не находит, но `sshd -T` показывает действующее значение `port 22` (применённое по умолчанию).

### 13. Какой риск возникает, если владельцем исполняемого файла будет `root` и на этот файл будет установлен `suid`?
При запуске такого файла любой пользователь системы получает эффективный UID `0` (права суперпользователя `root`) на время работы программы. Если это редактор (как `nano`), интерпретатор или программа с ошибкой безопасности, обычный пользователь сможет прочитать или изменить любые системные файлы (`/etc/shadow`, `/etc/sudoers`), назначить себе права `root` и полностью скомпрометировать систему (локальное повышение привилегий).
