<h2 class="auto-cursor-target">Current configurations</h2>
<table>
  <tbody>
    <tr>
      <th>Configuration</th>
      <th colspan="1">OS</th>
      <th>CMAKE/configuration options</th>
      <th>Compiler</th>
      <th>Environment</th>
    </tr>
    <tr>
      <td><a href=http://mediasdk.intel.com/buildbot/#/builders/19>build</a></td>
      <td>CentOS 7.3</td>
      <td>-DINSTALL_DRIVER_SYSCONF=OFF -DBUILD_TYPE=release</td>
      <td>gcc-6.3.1</td>
      <td>x11, wayland, opencl</td>
    </tr>
    <tr>
      <td><a href=http://mediasdk.intel.com/buildbot/#/builders/29>build-debug</a></td>
      <td>CentOS 7.3</td>
      <td>-DINSTALL_DRIVER_SYSCONF=OFF -DBUILD_TYPE=debug</td>
      <td>gcc-6.3.1</td>
      <td>x11, wayland, opencl</td>
    </tr>
    <tr>
      <td><a href=http://mediasdk.intel.com/buildbot/#/builders/32>build-release-internal</a></td>
      <td>CentOS 7.3</td>
      <td>-DINSTALL_DRIVER_SYSCONF=OFF -DBUILD_TYPE=release-internal</td>
      <td>gcc-6.3.1</td>
      <td>x11, wayland, opencl</td>
    </tr>
    <tr>
      <td><a href=http://mediasdk.intel.com/buildbot/#/builders/37>build-gcc-9.2.0</a></td>
      <td>CentOS 7.3</td>
      <td>-DINSTALL_DRIVER_SYSCONF=OFF -DBUILD_TYPE=release</td>
      <td>gcc-9.2.0</td>
      <td>x11, wayland, opencl</td>
    </tr>
    <tr>
      <td><a href=http://mediasdk.intel.com/buildbot/#/builders/38>build-clang-9.0</a></td>
      <td>Ubuntu 18.04</td>
      <td>-DINSTALL_DRIVER_SYSCONF=OFF -DBUILD_TYPE=release</td>
      <td>clang 9.0</td>
      <td>x11, wayland, opencl</td>
    </tr>
  </tbody>
</table>
<p class="auto-cursor-target">See <a href="https://github.com/Intel-Media-SDK/product-configs/blob/master/conf_media_driver.py">conf_media_driver.py</a> for detailed CI configurations and command lines and also <a href="https://github.com/Intel-Media-SDK/MediaSDK/wiki/Media-SDK-CI-build-configurations">Media SDK CI build</a> configurations.</p>