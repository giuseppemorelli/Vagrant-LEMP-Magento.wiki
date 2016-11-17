### Q: Can't download the `giuseppemorelli/lemp-magento-stack` box with Mac OS X

### A: The issue is due to _libcurl_ of Vagrant in version 1.8.7
To fix it, you have to link /opt/vagrant/embedded/bin/curl to OS X's curl binary:

```
ln -s /usr/bin/curl /opt/vagrant/embedded/bin/curl
```

Please, check the discussion on [issue #1](https://github.com/gmdotnet/Vagrant-LEMP-Magento/issues/1)

Thanks to [Michele](https://github.com/WaPoNe) for the solution

---