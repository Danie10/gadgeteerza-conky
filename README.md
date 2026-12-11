# GadgeteerZA Conky

Conky is a free, light-weight system monitor for X, that displays any kind of information on your desktop. It's official project is at https://github.com/brndnmtthws/conky.

This project shares the Conky code I'm using for my computer's performance stats on the desktop. The screenshot below shows the current setup I have, and I shared a video about my initial install at https://youtu.be/ItZAMXO-FIA, which shows the temperature color automatically changing between red and green depending on whether the temperature value is above or below a certain threshold. In this case I set it to 55 just for illustrative purposes, but you could make that 75 or any other value.

![Screenshot](images/conky-screenshot.jpg)

# INSTALLATION
The conky.conf file is normally found on Linux at ~/.config/conky/conky.conf.

The temp_alerts.lua, sensor_stats.sh and the gpu_stats.sh files should go into ~/scripts (and al must be given executable permissions). The temp script handles the cooldown (so that it does not announce continuously) and the specific voice. Can run espeak-ng-v en+f2 "System alert. Drive temperature critical." from your terminal to see if espeak installed and hear what it would sound like. The gpu_stats file checks the GPU metrics once every 10 seconds only, and outputs it into a format that execpi cann display directly from inside conky.conf. Yes the VRAM Usage bar is different from the others, but the others were flickering on and off for the progress bar.

If you see the HDD drive temps then permissions are fine for user to execute sudo commands. Otherwise you need to add your user to the sudoers group.

To keep GPU stats in memory and lighten the polling I ran `sudo systemctl enable --now nvidia-persistenced` to make this persistent.

# Zram usage display in Conky
I added this line on 17 November 2022. The reason is that the normal swap variables in Conky are read from the '/proc/meminfo' file, but these swap stats appear to only show the uncompressed data used and do not agree at all with the output of the zramctl command.

We can read the formatted output of /sys/block/zram0/mm_stat but the varying whitespace separations really throw things out of alignment (it seems to right aline the columns and adjust spacing). This would have been useful if the bytes returned could have been formatted and calculated, but Conky does not provide this functionality natively.

So working with the zramctl command, I found it has a number of useful options to control the output displayed. You can trim space (using --raw) and also specify no headings, and even specify just a specific column to filter on by providing its name. So using a command such as 'zramctl --raw --noheadings --output TOTAL' will return just the single value for the TOTAL used in Zram.

Again this includes the qualifying suffix, and at differing powers, so we cannot use these outputs to calculate anything useful like a percentage, but for now, the display will at least be tidy, and will make sense.

I've not included a test condition so if you do not use Zram, then you can just comment out that line.

# Changes for Nvidia
For some reason the built-in Conky nvidia commands seemed to stop working in 2024. I've switch so long to using the nvidia-smi command instead. Whilst the values display fine, I've not yet found a way to replicate the Nvidia Bar function which used to show a % progress bar for GPU utilisation. This is not ideal but I'm open to ideas. For now at least it all works fine apart from the GPU bars.

# Changes for NVMe drive
I bought a NVMe drive and these can run hot. So I added a section that will run nvme-cli to return the temperate as a numeric value. This will show red if the temp is at 70 C or above, or green if below 70 C.

Note that nvme-cli needs sudo to run, so to get the command running inside Conky without needing the password, you need to allow the command to run without a passwords. To do this:
1. Execute 'sudo visudo' or if you have nano run 'sudo EDITOR=nano visudo'
2. At the bottom of that file add a line 'your_user ALL=(ALL) NOPASSWD: /usr/sbin/nvme' where your_user is your login name.

# Network stats not showing
I noticed my network stats went blank, and it was because the network interface name had changed. You can verify inside the directory /sys/class/net/ what the network interface name is. It may show as enp4s0 or enp5s0, but the lines in the Conky config file need to all referenc ethe correct interface name.

# Massive rewrite on 4 Feb 2026
Netdata highlighted the massive inefficiencies in my Conky config (really bad and wearing my drive out). I used Google Gemini to rewrite most of the core of my config to use memory cache where possible, cut down on repeated queries, and to spread out the queries better. Everything was firing instantly every 3 seconds on the old config. Now some queries are every 10 seconds, some are every minute or 5 minutes. Resource usage should now be a good 70% less.

# Another rewrite on 5 Feb 2026
This adds temperatures for two hard drives in addition to the NVMe drive. The big addition though is adding voice alerts if the temperatures go out of their green zones, using the espeak command. Note the Lua script is required to prevent voice alerts being continuously repeated on refresh.

# Changes in Mar 2026
I migrated to EndeavourOS and switched from using drive mounts at /run/media/user/1000 to /mnt so some paths were changed for this. I also added a line to show the Nvidia driver version as I get quicker updates now from Arch repos. The temp readings were optimised a bit, and fan config had to be fixed to work with the new OS.

# Changes April 2026
1. Removed the drive space checks for the Windows drives as they are not used and I am now no longer mounting them on boot. They get auto loaded if used, but the Conky pings were keeping them mounted the whole time.
2. The temp check for the NVMe drive was not reading the correct variable so that was adjusted (the migration between Linux distros caused this change).
3. Screenshot updated to reflect latest changes.

# Changes on 1 May 2026
1. Removed all the individual calls inside conky.conf that were checking GPU metrics and this lightens the resource calls ton the GPU dramatically. They are now called once in a new gpu_stats.sh file. The gpu_stats.sh file outputs a display format that execpi can merge inside conky.conf.
2. Added the VRAM Usage metric to show how much VRAM is in use (I'm experimenting with local AI). As it renders from the gpu_stats file I noticed none of teh standard progress bars worked all the time (they sometimes showed 0% progress) so I went with a text based options that looks a bit different from the other bars.

# Changes 12 May 2026
1. I ran out of free space on my boot drive today and it happened because ghost files were created when my backup drive should have been mounted. So I adapted the Conky config to now go red if boot drive is more than 90% used.
2. The temp_alerts.lua file was also adapted to now cater for the drive space alert, as well as the temps it was previously monitoring.
3. Screenshot updated.

# Changes 20 May 2026
Conky update yesterday made the background opaqueness disappear. Did tweaks to get it back.

# Changes 8 August 2026
I consolidated 4 separate sensors calls (CPU temp, fan1, fan2, fan3 — previously at mixed 10s/15s intervals) into one sensors call every 10 seconds via a new sensor_stats.sh script (same pattern as gpu_stats.sh), caching output to /tmp/sensors_cache and writing each value to its own small file. Initially tried this as one long inline execi command directly in conky.conf, but that hit conky's default text_buffer_size (256 bytes) and got silently truncated, dropping the Rear Fan reading. Moving the logic into an external script keeps the conky.conf line short and avoids the buffer limit. This is about a 75% cut in hardware sensor polling.

# Changes 5 September 2026
I fixed conky's window pinning to monitor 3, which had drifted after rotating monitor 1 to portrait — the real cause was a stale absolute-position KWin rule, not conky.conf itself. Fixed two silent bugs: NVMe temp was actually reading a hard drive's hwmon node (wrong threshold applied), and the root-disk "almost full" alert had never fired due to an invalid execi. Migrated window transparency to conky's current own_window_colour setting. Optimised gpu_stats.sh and sensor_stats.sh to cut subprocess forks (59→6 and 19→7 per run) and dropped two sudo smartctl polls in favour of free hwmon sysfs reads.

# Changes 22 September 2026
1. Label text was hard to read against the background, so the label colours are now defined once in conky.config as color1 (#D8D8D8, labels, was X11 grey #BEBEBE) and color2 (#E8E8E8, top-process rows, was lightgrey #D3D3D3). Every hardcoded grey/lightgrey in conky.conf and gpu_stats.sh now uses these, so brightness can be tuned in one place.
2. Top Processes header re-spaced so the Name / PID / CPU% / MEM% titles line up better with the columns below.
3. Screenshot updated.

# Changes 9 October 2026
1. The VRAM Usage bar now uses conky's native `execibar` (fed from `/tmp/gpu_vram_perc`, written by gpu_stats.sh) instead of the text-block bar, so it looks the same as the CPU, RAM and swap bars.
2. Top Processes: removed the leading space so the Name column and header align left with the rest of the display; the PID, CPU% and MEM% columns stay where they were.
3. Screenshot updated.

# Changes 20 November 2026
1. Drive changes on my system: the old Home hard drive was removed and /home now lives on a second NVMe drive (KLEVV), alongside the Samsung NVMe root drive. The 4TB WD backup hard drive stays.
2. Drive Temps now shows Root NVMe, Home NVMe and Backup. sensor_stats.sh now matches drives by model name (Samsung*, KLEVV*, WDC WD40EZAZ*) instead of by sdX letter, because the letters shift whenever a drive is added or removed. If your drives differ, edit the model patterns in the case statements in sensor_stats.sh. The temps are written to /tmp/nvme_temp, /tmp/nvme_home_temp and /tmp/backup_temp.
3. Conky 1.25 auto-selects the Wayland backend in a Wayland session (ignoring the deprecated out_to_x), and that backend crashes with this config. conky.conf now sets output_backend = 'x11' to force X11/Xwayland.
4. Voice alerts now say "boot drive", "home data drive" and "backup drive" instead of the raw device labels (spoken names are set in the spoken_names table at the top of temp_alerts.lua). The backup drive voice alert now triggers at 65°C instead of 70°C.
5. Screenshot updated.

# Changes 22 November 2026
1. GPU temperature was showing 0°C after updating to Nvidia driver 620.73. This driver now reports the temperature with decimals (e.g. 46.91), which gpu_stats.sh treated as invalid and replaced with 0. That also meant the GPU voice alert could never fire. gpu_stats.sh now drops the decimals and shows whole degrees.

# Changes 11 December 2026
1. Conky appeared to be "crashing" repeatedly - the whole panel would vanish from the desktop. It was not crashing. The process stayed alive the whole time (one instance ran for 7h54m on only 3 minutes of CPU and exited only when killed), and the X window was still mapped and being drawn to. The cause was a KWin window rule in ~/.config/kwinrulesrc (not in this repo) with wmclass=Conky that set opacityinactive=46 with opacityinactiverule=2, meaning Force. Conky sets skip_taskbar and skip_pager and never takes focus, so it counts as inactive permanently, and that 46% multiplied with conky's own ~51% background alpha (own_window_color = '#82000000') left the panel at roughly 23% opacity - invisible over a photo wallpaper. Relaunching never helped because the rule matches on window class and reapplies to every new instance. The rule looks like it was created by accident on 2 December 2026 while setting up GloboNote window rules: it still carried a leftover title=System Updates from those rules. Fixed by setting opacityinactiverule to 0, then removing the dead opacityinactive and title keys, leaving the rule to do only decorationpolicy=none.
2. Useful diagnostic if the panel ever disappears again: run `xprop -root _NET_CLIENT_LIST_STACKING`. If conky's window ID is in that list, conky is alive and drawing, and the problem is compositing, opacity or stacking - not a crash. Do NOT restart it in that case, because the old instance is still running and you just end up with two stacked semi-transparent copies. Remember too that conky sits in the "below" window layer, so any ordinary window opened on that monitor will simply cover it.
3. Cleared the conky 1.25 deprecation warnings that were logged on every start (config change made 10 December). own_window_colour was renamed to own_window_color (same value), and out_to_console and out_to_ncurses were removed - both warn even when set to false, both were already default-false, and both are superseded by output_backend = 'x11'. No behaviour change.
4. The "font index 0 out of range (0 loaded)" warning in the log is harmless and has been left alone. Good Times is installed correctly (~/.fonts/good times rg.ttf, and fc-match resolves it). The warning fires exactly once per start, at window creation before any text is drawn, which is conky asking for font metrics before its font list is populated. A genuinely missing font would complain on every redraw instead.
