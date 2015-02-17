Each release should have a ticket with the following tests to be run:

- [ ] Run autotest suite
- [ ] Surface Data
    - [ ] Download LCP from CONUS ( win32 :white_circle: win64 :white_circle: linux :white_circle: )
    - [ ] Download LCP from Alaska ( win32 :white_circle: win64 :white_circle: linux :white_circle: )
    - [ ] Download LCP from Hawaii ( win32 :white_circle: win64 :white_circle: linux :white_circle: )
    - [ ] Download US SRTM ( win32 :white_circle: win64 :white_circle: linux :white_circle: )
    - [ ] Download US SRTM outside of CONUS, expected fail ( win32 :white_circle: win64 :white_circle: linux :white_circle: )

- [ ] Weather Models
    - [ ] Run WindNinja from a directory other than C: and download nomads files( win64 :white_circle: )

Status:
- :white_circle: -> to be run
- :white_check_mark: -> passed
- :red_circle: -> fail