Wekan can be installed on a variety of platforms. Only the newest Wekan is supported. Please
check you are running the latest Wekan, because old versions of Wekan have old Node.js and
other vulnerabilities.

## Development

These installations methods are best suited for development on Wekan.

* [Virtual appliance](https://github.com/wekan/wekan/wiki/virtual-appliance) - old
* [Source](https://github.com/wekan/wekan/wiki/Source) for development usage only. Source, Snap, Docker, Sandstorm, Meteor bundle and Windows build instructions.
* [Vagrant](https://github.com/wekan/wekan/wiki/Vagrant)
* Upcoming:
  * [Friend](https://github.com/wekan/wekan/wiki/Friend) - Snap Standalone Wekan

## Docker

Keep backups, Docker is more complex compared to other methods. Use only if you have time to test new 
release first, and it's critical nothing gets broken. Because Docker does not have automatic updates,
please keep behind firewall, without any ports open to Internet, because Wekan gets new security etc
updates to Node.js and other dependencies often.

* [Docker](https://github.com/wekan/wekan/wiki/Docker)
  * [Mac](https://github.com/wekan/wekan/wiki/Mac)
  * [SLES 64bit](https://github.com/wekan/wekan/wiki/Install-Wekan-Docker-on-SUSE-Linux-Enterprise-Server-12-SP1)
  * [Windows](https://github.com/wekan/wekan/wiki/Windows) + build from source
* [Proxy](https://github.com/wekan/wekan/issues/1480)

## Hardware / NAS

* [Qnap TS-469L](https://github.com/wekan/wekan/issues/1180)
* [Raspberry Pi](https://github.com/wekan/wekan/wiki/Raspberry-Pi)

## IaaS

* [AWS](https://github.com/wekan/wekan/wiki/AWS)
* [Azure](https://github.com/wekan/wekan/wiki/Azure)
* [Google Cloud](https://github.com/wekan/wekan/wiki/Google-Cloud) ?
* [OpenShift](https://github.com/wekan/wekan/wiki/OpenShift)
* [OVH and Kimsufi](https://github.com/wekan/wekan/wiki/OVH)

## OpenVZ

* [OpenVZ](https://github.com/wekan/wekan/wiki/OpenVZ)

## Operating Systems

* [Debian 64bit](https://github.com/wekan/wekan/wiki/Debian)
* [FreeBSD](https://github.com/wekan/wekan/wiki/FreeBSD)
* [SmartOS](https://github.com/wekan/wekan/wiki/SmartOS)

## Platforms

* [Cloud Foundry](https://github.com/wekan/wekan/wiki/Cloud-Foundry) ?
* [Cloudron](https://github.com/wekan/wekan/wiki/Cloudron) - Standalone Wekan
* [Heroku](https://github.com/wekan/wekan/wiki/Heroku) ?
* [Indiehosters](https://github.com/wekan/wekan/wiki/Indiehosters) - Standalone Wekan
* [Scalingo](https://github.com/wekan/wekan/wiki/Scalingo) - Standalone Wekan
* [Uberspace](https://github.com/wekan/wekan/wiki/Install-latest-Wekan-release-on-Uberspace)
* [Univention](https://github.com/wekan/wekan/wiki/Univention)

# More

[Features](https://github.com/wekan/wekan/wiki/Features)

[Integrations](https://github.com/wekan/wekan/wiki/Integrations)

[install_source]: https://github.com/wekan/wekan/wiki/Install-and-Update#install-manually-from-source
[installsource_windows]: https://github.com/wekan/wekan/wiki/Install-Wekan-from-source-on-Windows
[cloudron_button]: https://cloudron.io/img/button.svg
[cloudron_install]: https://cloudron.io/button.html?app=io.wekan.cloudronapp
[docker_image]: https://hub.docker.com/r/wekanteam/wekan/
[heroku_button]: https://www.herokucdn.com/deploy/button.png
[heroku_deploy]: https://heroku.com/deploy?template=https://github.com/wekan/wekan/tree/master
[indiehosters_button]: https://indie.host/signup.png
[indiehosters_saas]: https://indiehosters.net/shop/product/wekan-20
[sandstorm_button]: https://img.shields.io/badge/try-Wekan%20on%20Sandstorm-783189.svg
[sandstorm_appdemo]: https://demo.sandstorm.io/appdemo/m86q05rdvj14yvn78ghaxynqz7u2svw6rnttptxx49g1785cdv1h
[scalingo_button]: https://cdn.scalingo.com/deploy/button.svg
[scalingo_deploy]: https://my.scalingo.com/deploy?source=https://github.com/wekan/wekan#master
[wekan_mongodb]: https://github.com/wekan/wekan-mongodb
[wekan_postgresql]: https://github.com/wekan/wekan-postgresql
[wekan_cleanup]: https://github.com/wekan/wekan-cleanup
[wekan_logstash]: https://github.com/wekan/wekan-logstash
[autoinstall]: https://github.com/wekan/wekan-autoinstall
[autoinstall_issue]: https://github.com/anselal/wekan/issues/18
[debian_wheezy_devuan_jessie]: https://github.com/wekan/sps
