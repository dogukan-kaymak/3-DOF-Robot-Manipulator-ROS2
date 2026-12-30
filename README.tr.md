# 3 Serbestlik Dereceli (3-DOF) Robotik Manipülatör - ROS2 & MoveIt2

![ROS2](https://img.shields.io/badge/ROS2-Jazzy-blue.svg) ![Docker](https://img.shields.io/badge/Docker-Konteynerli-2496ED.svg) ![Micro-ROS](https://img.shields.io/badge/Micro--ROS-XRCE__DDS-yellow.svg) ![MoveIt2](https://img.shields.io/badge/MoveIt2-Y%C3%B6r%C3%BCnge%20Planlama-orange.svg) ![Hardware](https://img.shields.io/badge/Donan%C4%B1m-ESP32-brightgreen.svg)

*Read this in [English](README.md).*

## Genel Bakış
Bu proje, sıfırdan tasarlanıp üretilmiş **3 Serbestlik Dereceli (3-DOF) Seri Robot Manipülatörü**'nün tam donanım ve yazılım mimarisini içermektedir. Sistem, ileri kinematik hesaplamaları, gerçek zamanlı donanım kontrolünü ve **ROS2** ile **MoveIt2** kullanılarak yapılan yüksek seviyeli yörünge planlamasını bir araya getirmektedir.

Proje; 3 boyutlu mekanik tasarım (Autodesk Inventor), gömülü sistemler (ESP32/Arduino) ve Robotik İşletim Sistemleri (ROS2) alanlarındaki çok disiplinli mühendislik yetkinliklerini sergilemektedir.

| Donanım | CAD modeli |
|---|---|
| <img src="photos/ROS2_Manipulator_Physical_Hardware.jpeg" height="320" alt="Donanım"> | <img src="photos/ROS2_Manipulator_CAD_Model.png" height="320" alt="CAD modeli"> |

![RViz içinde MoveIt2 ile planlama](photos/ROS2_Manipulator_RViz_UI.jpeg)

## Anahtar Özellikler

*   **Docker Konteynerizasyonu:** Tüm ROS2 Jazzy ekosistemi Docker kullanılarak konteynerize edilmiştir. Bu mimari, kütüphane çakışmalarını ("dependency hell") sıfıra indirir ve sistemin farklı bilgisayarlarda anında çalışabilmesine (plug-and-play) olanak tanır.
*   **Özel Mekanik Tasarım:** Autodesk Inventor kullanılarak modellenmiş eklemli robot kolu tasarımı. Parçalar tork ve yapısal bütünlük (rigidity) hesaba katılarak 3D yazıcı ile üretilmiştir.
*   **ROS2 Mimarisi:** Modüler ROS2 çalışma alanı (workspace) şu paketleri içerir:
    *   `mechanism_308_description`: RViz'de 3D dijital ikiz (Digital Twin) için URDF modelleri.
    *   `mechanism_308_moveit_config`: Çarpışma algılayıcı ters kinematik (IK) ve hareket planlaması için MoveIt2 konfigürasyonu.
    *   `mechanism_308_hardware`: Dijital ikiz ile fiziksel ESP32 denetleyicileri arasında köprü kuran özel `ros2_control` donanım arayüzü.
*   **Micro-ROS ile Gömülü Sistem Entegrasyonu:** Standart seri haberleşme yerine endüstri standardı olan **Micro-ROS** kullanılarak ESP32, ROS2 ağına birinci sınıf bir düğüm (node) olarak dahil edilmiştir. Micro XRCE-DDS ara yazılımı (middleware) sayesinde, MoveIt2'den gelen yörünge verileri anında işlenerek eşsiz bir "Hardware-in-the-Loop" (HIL) mimarisi yaratılmıştır.
*   **Denavit-Hartenberg (DH) & Kinematik:** İleri ve ters kinematik, DH parametreleri üzerinden parametrik olarak çözülmüştür. Yörünge planlamasında "tekillik" (singularity) sorunlarından kaçınmak için Jacobian matris analizleri yapılmıştır.
*   **Serbest Sürüş (Free-Drive) & Öğretme Modu:** Motor torklarını keserek robotun insan eliyle fiziksel olarak yönlendirilmesine olanak tanıyan özel Python düğümü (`free_drive.py`). Bu esnada eklem açıları gerçek zamanlı olarak RViz'e aktarılır, böylece robota fiziksel yörünge öğretilebilir ve dinamik sıfır (Home) noktası atanabilir.
*   **Gerçek Zamanlı HIL (Hardware-in-the-Loop):** Windows (WSL) ve ESP32 mikrodenetleyicileri arasındaki seri haberleşme yönlendirmesi sayesinde, MoveIt2'nin ürettiği eklem uzayı yörüngeleri düşük gecikmeyle (low-latency) donanıma aktarılır.

> **Not:** Dockerfile ve ESP32 için Micro-ROS yazılımı henüz bu depoda yok. `Documentation/` altındaki kodlar tek başına çalışan motor ve PID testleridir.

## Klasör Yapısı

*   `CAD-Models/`: Evrensel uyumluluk için dışa aktarılmış, ROS2 adlandırmasıyla senkronize `mechanism_308.step` 3D modeli.
*   `ROS2-Workspace/`: ROS2 paketlerini ve Python yürütme düğümlerini içeren ana `colcon` çalışma alanı.
*   `photos/`: Fiziksel robotun donanım görselleri.
*   `Motor_Test/` & `Motor_PID_Test/`: PID hız/konum kontrolü ve enkoder okumaları için ESP32'ye gömülü C/C++ yazılımları.
