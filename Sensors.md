# Sensors YAML format
```
sensors:
  - id: 30000000000000000000000000000000
    sensor_type: GPS_UTM
    hardware_id: gps_utm
  - id: 20000000000000000000000000000000
    sensor_type: Relative_6DoF_Pose
    hardware_id: wheel_odometry
    pose_measurement_covariance:
      rows: 6
      cols: 6
      data:
        - 1e-7 
        - 0.0 
        - 0.0 
        - 0.0 
        - 0.0 
        - 0.0 
        - 0.0 
        - 1e-7
        - 0.0 
        - 0.0 
        - 0.0 
        - 0.0
        - 0.0 
        - 0.0 
        - 1e-7 
        - 0.0 
        - 0.0 
        - 0.0
        - 0.0 
        - 0.0 
        - 0.0 
        - 1e-5 
        - 0.0 
        - 0.0
        - 0.0 
        - 0.0 
        - 0.0 
        - 0.0 
        - 1e-5 
        - 0.0
        - 0.0 
        - 0.0    
        - 0.0    
        - 0.0 
        - 0.0 
        - 1e-5
  - id: 70e4709effffffff0100000000000000
    sensor_type: IMU
    hardware_id: imu0
    sigmas:
      gyro_noise_density: 0.0008726646
      gyro_bias_random_walk_noise_density: 4.9e-06
      acc_noise_density: 0.002
      acc_bias_random_walk_noise_density: 1e-06
    saturation_accel_max_mps2: 150
    saturation_gyro_max_radps: 7.5
    gravity_magnitude_mps2: 9.808083883386614
ncameras:
  - label: Wolle Jan2016
    id: abc20168e058621f7036b5e765d23011
    cameras:
      - camera:
          label: cam0
          id: abc201618058621f7036b5e765d23011
          line-delay-nanoseconds: 0
          image_height: 400
          image_width: 640
          type: unified-projection
          intrinsics:
            rows: 5
            cols: 1
            data:
              - 2.450101392897661
              - 585.5565443013594
              - 587.1275364964213
              - 320.3220306971041
              - 202.3575802983778
          distortion:
            type: radial-tangential
            parameters:
              rows: 4
              cols: 1
              data:
                - 0.348473927653777
                - 7.721781392289327
                - 0.003483211361958577
                - 0.01036155222697889
        T_B_C:
          rows: 4
          cols: 4
          data:
            - 0.08741661559853542
            - -0.5750196481714965
            - -0.8134560464671867
            - -4.067791041974282
            - -0.9960328243354618
            - -0.06409398112432396
            - -0.06172985039636397
            - -0.1473694843505855
            - -0.01664175963113873
            - 0.8156251380385249
            - -0.578341323126764
            - -1.226949727123816
            - 0
            - 0
            - 0
            - 1
      - camera:
          label: cam1
          id: abc201621058621f7036b5e765d23011
          line-delay-nanoseconds: 0
          image_height: 400
          image_width: 640
          type: unified-projection
          intrinsics:
            rows: 5
            cols: 1
            data:
              - 2.372120703260149
              - 571.7245301920677
              - 572.0517368364426
              - 319.4093093738886
              - 203.6315049297259
          distortion:
            type: radial-tangential
            parameters:
              rows: 4
              cols: 1
              data:
                - 0.3201909911826307
                - 6.744111078935246
                - 9.051036420836872e-05
                - 0.00402961210832562
        T_B_C:
          rows: 4
          cols: 4
          data:
            - -0.9515638907515731
            - 0.01729228377516882
            - -0.3069643932764306
            - -2.679454069864038
            - -0.222108404123415
            - -0.7290250198656296
            - 0.6474491309961486
            - 0.926790230932264
            - -0.2125888488032189
            - 0.6842685856677605
            - 0.6975546459115334
            - -0.7122446090632024
            - 0
            - 0
            - 0
            - 1
      - camera:
          label: cam2
          id: abc201631058621f7036b5e765d23011
          line-delay-nanoseconds: 0
          image_height: 400
          image_width: 640
          type: unified-projection
          intrinsics:
            rows: 5
            cols: 1
            data:
              - 2.498539195111843
              - 586.2573576683152
              - 588.0229900841979
              - 317.6711119854995
              - 202.1988131046085
          distortion:
            type: radial-tangential
            parameters:
              rows: 4
              cols: 1
              data:
                - 0.2553539359532276
                - 8.899934063206661
                - -0.003670742939553496
                - -0.001575901096883418
        T_B_C:
          rows: 4
          cols: 4
          data:
            - -0.08759522648006302
            - -0.3415335365433728
            - 0.9357787771231423
            - -0.05168059054047079
            - 0.9945055015699362
            - -0.08403844922992842
            - 0.06242072090387057
            - 0.04691951147375946
            - 0.05732262768782193
            - 0.9361048992859753
            - 0.3470183480563496
            - 0.03141064986508479
            - 0
            - 0
            - 0
            - 1
      - camera:
          label: cam3
          id: abc201641058621f7036b5e765d23011
          line-delay-nanoseconds: 0
          image_height: 400
          image_width: 640
          type: unified-projection
          intrinsics:
            rows: 5
            cols: 1
            data:
              - 2.477500912852093
              - 586.4654439915045
              - 586.8843759385044
              - 320.3319232873668
              - 203.2652308172224
          distortion:
            type: radial-tangential
            parameters:
              rows: 4
              cols: 1
              data:
                - 0.3369673818557883
                - 8.213498767162553
                - 0.003406167507494326
                - -0.001131546954250204
        T_B_C:
          rows: 4
          cols: 4
          data:
            - 0.9570136909188174
            - 0.04526820851561915
            - -0.2864883674631988
            - -2.490370034325942
            - -0.2206788916523241
            - 0.7546203708546804
            - -0.6179392548384076
            - -1.061153428179183
            - 0.1882169550626196
            - 0.6545982624395906
            - 0.7321717644364775
            - -0.8074209840249975
            - 0
            - 0
            - 0
            - 1
mission_sensors_associations:
  - mission_id: 61a8c93a000000000100000000000000
    sensor_ids:
      - sensor_id: 30000000000000000000000000000000
      - sensor_id: 20000000000000000000000000000000
      - sensor_id: 70e4709effffffff0100000000000000
mission_ncamera_associations:
  - mission_id: 61a8c93a000000000100000000000000
    ncamera_id: abc20168e058621f7036b5e765d23011
sensor_system:
  sensor_system_id: 1350719effffffff0200000000000000
  reference_sensor_id: 70e4709effffffff0100000000000000
  sensor_id_with_extrinsics:
    - sensor_id: 30000000000000000000000000000000
      extrinsics:
        extrinsics_type: transformation
        T_R_S:
          rows: 4
          cols: 4
          data:
            - -0.9501983430717216
            - -0.06255522832539491
            - 0.3053030498257642
            - -1.027780635366453
            - -0.03412157606095242
            - 0.9946405771310491
            - 0.0976004117385271
            - 0.02681600204885223
            - -0.3097722177195237
            - 0.08232232828079566
            - -0.9472403113231391
            - 0.5341905579036688
            - 0
            - 0
            - 0
            - 1
    - sensor_id: 20000000000000000000000000000000
      extrinsics:
        extrinsics_type: transformation
        T_R_S:
          rows: 4
          cols: 4
          data:
            - -0.9501983430717216
            - -0.06255522832539491
            - 0.3053030498257642
            - -1.027780635366453
            - -0.03412157606095242
            - 0.9946405771310491
            - 0.0976004117385271
            - 0.02681600204885223
            - -0.3097722177195237
            - 0.08232232828079566
            - -0.9472403113231391
            - 0.5341905579036688
            - 0
            - 0
            - 0
            - 1
```