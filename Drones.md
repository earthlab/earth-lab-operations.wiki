Earth Lab drone repository: https://github.com/earthlab/el-drones

Current Earth Lab drones 
* DJI M600 (6-rotor) ID: FA3EMKTK9N
    * Use Cases
         * heavy payload flights, e.g., kernel camera. Can support lidar and hyperspectral if needed down the road
    * Vendor for troubleshooting: DJI support: https://www.dji.com/support
    * Flight Planning: Map Pilot Pro (iOS, currently on iPad)
* DJI M300 RTK (4-rotor) ID: FA37PNRWLH
    * Use Cases
         * heavy payload flights, currently equipped with MicaSense Dual Camera system
         * can support lidar and hyperspectral, and thermal, if needed down the road
    * Vendor for troubleshooting: DJI support: https://www.dji.com/support
        * download DJI Assistant 2 for Matrice Enterprise
    * Flight Planning: DJI Pilot, currently Android, on smart controller. UgCS is also another option for flight planning.
        * [Terrain following in DJI Pilot](https://www.youtube.com/watch?v=Q2fEdt21jNo&ab_channel=DJIEnterprise)
        * upload either by direct USB connection, or bluetooth via laptop worked as well.
        * [mapping mission basics video](https://www.youtube.com/watch?v=92RgLBJcViI&ab_channel=DJIEnterprise)
    * flight execution
        * once micasense is powered on via M300, connect to its wifi at http://192.168.10.254/ to ensure everything is working properly
        * trigger mode on micasense web interface is currently set to Overlap. Set height to same as in DJI pilot for flight plan (ensure units are the same!). Height tolerance, I have set to 10m. DJI Pilot should be set to 'timed interval' photo mode.
    * Data Processing
        * [Manually capture an image of the calibration panel](https://support.micasense.com/hc/en-us/articles/1500001975662), either from the web interface or manually pressing the capture button on the camera (red button). With two people in the field, one can press the capture button to verify the image and one can hold the UAV over the panel. 
            * [Note how to utilize the calibration images in Metashape](https://support.micasense.com/hc/en-us/articles/360002693373-Process-MicaSense-sensor-data-in-Agisoft-Metashape)
        * Red camera SD card filename mapping, IMG_0000_1 == IMG_IMAGNEUMBER_BAND, i believe
            * 1 == Blue
            * 2 == Green
            * 3 == Red
            * 4 == NIR
            * 5 == Red Edge
        * Blue camera SD card filename mapping, IMG_0000_1 == IMG_IMAGNEUMBER_BAND, i believe
            * 6 == Blue-444
            * 7 == Green-531
            * 8 == Red-650
            * 9 == Red edge-705
            * 10 == Red edge-740
* DJI Phantom 4 Pro (4-rotor) ID: FA3KNPAXCR
    * Use Cases
         * high-res natural color orthomosaic and structure
    * Vendor for troubleshooting: DJI support: https://www.dji.com/support
    * Flight Planning: Map Pilot Pro (iOS, currently on iPad)
    

Data processing: https://github.com/earthlab/el-drones/blob/master/docs/03_post-mission_agisoft_metashape_workflow.md
* Typical workflow using Agisoft Metashape ([current licenses](https://docs.google.com/spreadsheets/d/1_qvB9C3G6XwuJrlLi8RPSpw5xS-kf-VXbsGDnKt1EKE/edit#gid=0)) is:
1) load cameras, deselect any cameras that are not relevant to processing
   * if a multispectral camera, have a folder containing images for each band. Select high contrast band as main camera, typically green band.
2) Align Cameras, generates sparse point cloud
3) Remove points obviously bad points from sparse point cloud
4) Create Dense Point Cloud
5) Remove obvious bad points from Dense Point Cloud
6) Create DEM from Dense Point Cloud
7) Create orthomosaic
            8) Export products needed (e.g., Dense Point Cloud, DEM, orthomosaic)


Drone piloting instructions – pilots who are certified for FAA Part 107 can fly the equipment by themselves or whenever they wish, but need to have contacted the Director of Flight Operations with your Remote Pilot Certificate credentials to be put on the CU Boulder list of approved Part 107 pilots. Pilots who are certified via CU's Certificate of Authorization need to complete CU's flight school, which is offered https://www.colorado.edu/isc/flight-operations/ground-school-dates

Drone purchasing information – purchasing can be done as needed under $10000 with a procurement card. Larger invoices must be formally approved by CIRES. When drone is acquired, it needs to be registered with FAA for $5, and registration number attached to drone body. Registration is done via https://faadronezone.faa.gov/