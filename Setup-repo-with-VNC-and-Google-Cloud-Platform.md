1. Open SSH of GCP
2. Create ed25519 key: `ssh-keygen -t ed25519 -C "<email-address>"`
3. Add public key to repos deploy keys (Settings → Deploy Keys → Add deploy key → Check "allow write access")
4. `git clone <ssh-link>`
5. Copy the installation script to `~` with `cp ELA-ObjectSLAM/ros_install.sh ros_install.sh` and `cp ELA-ObjectSLAM/startup.sh startup.sh`
6. **If not installed yet:** Install ROS and further dependencies for this project: `sudo bash ros_install.sh` . This will take a couple of minutes.
7. Create the following folderstructure:

    ```bash
    ~/cubeslam
      /src
        /ELA-ObjectSLAM
    ```

8. Dataset is located at `/home/datasets` , so all users can have access to it
9. Run `sudo bash startup.sh`
10. Open a separate terminal on your local machine and run `ssh -i <path-to-private-key> -D 9090 [USER]@[SERVER_IP]` (as described above)
11. Run the Chrome-command above
12. Visit `0.0.0.0`
13. `source /opt/ros/kinetic/setup.bash`
14. Go to your personal root folder
15. Now you can do amazing things! 🙂