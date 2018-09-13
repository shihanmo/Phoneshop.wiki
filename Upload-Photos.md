### HTML

<?php echo form_open_multipart

<?php echo form_upload('picture', '', 'class="form-control col-md-7 col-xs-12"'); ?>

### Php Code
                if ($_FILES["picture"]["name"]) {
                   // Get Max id 
                    $this->db->select_max('id');
                    $this->db->from('jewellery');
                    $query = $this->db->get();
                    $maxId = $query->result_array();
                    // Set Upload Path 
                    $config['upload_path'] = 'files/';           
                    $config['allowed_types'] = 'gif|jpg|png';
                    $qFile_name = 'prof_' . $maxId[0]['id'];
                    $type = $_FILES["picture"]["type"];
                    $type = explode('/', $type);
                    if ($type[1] == "jpeg")
                        $type[1] = 'jpg';
                    $qFile_name = $qFile_name . "." . $type[1];
                    $config['file_name'] = $qFile_name;
                    $this->load->library('upload', $config);
                    $this->upload->initialize($config);
                    $this->upload->do_upload('picture');
                    // crop image
                    $config['image_library'] = 'gd2';
                    $config['source_image'] = 'files/' . $qFile_name;
                    $config['new_image'] = 'files/thumb/' . $qFile_name;
                    $config['create_thumb'] = TRUE;
                    $config['maintain_ratio'] = TRUE;
                    $config['thumb_marker'] = "";
                    $config['width'] = 200;
                    $config['height'] = 200;
                    $this->load->library('image_lib', $config);
                    $this->image_lib->resize();
                    $this->image_lib->clear();
                    $this->image_lib->initialize($config);
                    if (!$this->image_lib->resize()) {
                        $this->upload_error = $this->image_lib->display_errors();
                        $this->image_lib->clear();
                        return false;
                    }
                    $this->load->model('Jeweldetailsm');
                    $jeweldtails = array(
                        'jid' => $maxId[0]['id'],
                        'type' => 1,
                        'image' => 'cp_' . $qFile_name
                    );
      
                    $data = array(
                        'picture' => $qFile_name
                    );
                    $this->db->where('id', $maxId[0]['id']);
                    $this->db->update('jewellery', $data);
                } 

