# LightHouse Ansible Role

Role for installing and configuring LightHouse.

## Requirements
- Ansible Core >= 2.16
- CentOS Stream 9
- Nginx
- systemd

## Variables

| Variable | Default | Description |
|---|---|---|
| lighthouse_archive_url | GitHub master archive | Download URL |
| lighthouse_archive_path | /tmp/lighthouse-master.tar.gz | Archive path |
| lighthouse_install_dir | /usr/share/nginx/html/lighthouse | Installation directory |
| lighthouse_nginx_port | 80 | Nginx port |

## Tasks
- Install Nginx.
- Download LightHouse.
- Extract static files.
- Configure Nginx.
- Validate Nginx configuration.
- Enable and start Nginx.

## Dependencies
None.

## Example
    - hosts: lighthouse
      become: true
      roles:
        - lighthouse

## License
MIT
