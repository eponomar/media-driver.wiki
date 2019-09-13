<h2 class="auto-cursor-target">Current configurations</h2>
<table>
  <tbody>
    <tr>
      <th>Configuration</th>
      <th colspan="1">OS</th>
      <th>CMAKE<span>/configuration</span> options</th>
      <th>Compiler</th>
      <th colspan="1">Environment</th>
    </tr>
    <tr>
      <td><a href=http://mediasdk.intel.com/buildbot/#/builders/19>build</a></td>
      <td>
        <span>CentOS 7.3</span>
      </td>
      <td>-DINSTALL_DRIVER_SYSCONF=OFF -DBUILD_TYPE=release</td>
      <td>
        <span>gcc-6.3.1</span>
      </td>
      <td colspan="1">x11, wayland, opencl</td>
    </tr>
    <tr>
      <td><a href=http://mediasdk.intel.com/buildbot/#/builders/29>build-debug</a></td>
      <td>
        <span>CentOS 7.3</span>
      </td>
      <td>-DINSTALL_DRIVER_SYSCONF=OFF -DBUILD_TYPE=debug</td>
      <td>
        <span>gcc-6.3.1</span>
      </td>
      <td colspan="1">x11, wayland, opencl</td>
    </tr>
    <tr>
      <td><a href=http://mediasdk.intel.com/buildbot/#/builders/32>build-release-internal</a></td>
      <td>
        <span>CentOS 7.3</span>
      </td>
      <td>-DINSTALL_DRIVER_SYSCONF=OFF -DBUILD_TYPE=release-internal</td>
      <td>
        <span>gcc-6.3.1</span>
      </td>
      <td colspan="1">x11, wayland, opencl</td>
    </tr>
    <tr>
      <td><a href=http://mediasdk.intel.com/buildbot/#/builders/37>build-gcc-9.2.0</a></td>
      <td>
        <span>CentOS 7.3</span>
      </td>
      <td>-DINSTALL_DRIVER_SYSCONF=OFF -DBUILD_TYPE=release</td>
      <td>
        <span>gcc-9.2.0</span>
      </td>
      <td colspan="1">x11, wayland, opencl</td>
    </tr>
  </tbody>
</table>
<p class="auto-cursor-target">See <a href="https://github.com/Intel-Media-SDK/product-configs/blob/master/conf_media_driver.py">https://github.com/Intel-Media-SDK/product-configs/blob/master/conf_media_driver.py</a> for detailed CI configurations and command lines.</p>
<p class="auto-cursor-target">See also <a href="https://github.com/Intel-Media-SDK/MediaSDK/wiki/Media-SDK-CI-build-configurations">Media SDK CI build configurations</a>.</p>