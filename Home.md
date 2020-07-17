# Membuat Aplikasi CRUD Menggunakan CodeIgniter 4

Pada kesempatan kali ini saya akan memberikan tutorial untuk membuat aplikasi CRUD menggunakan CodeIgniter.

Pada sebelumnya kita telah membaut Login Form, nah pada kali ini kita akan melanjutkan untuk membuat halaman ketika user berhasil login, maka user akan diarahkan ke halaman ``` User ``` yang dimana dihalaman tersebut user dapat melakukan CRUD (Create, Read, Update, dan Delete) terhadap akun user yang termuat di halaman ``` User```, selain itu user juga dapat melakukan Logout untuk kembali ke halaman ``` Login ```.

Berikut Langkah-langkah nya :

## 1. Membuat Fungsi Untuk Menampilkan Data

Fungsi untuk menampilkan data berguna untuk menampilkan semua data yang terdapat dalam database. Untuk membuat fungsi ini, kita dapat memodifikasi file ``` M_user ``` yang terletak di direktori ``` App/Models ``` lalu tambahkan kode berikut ini : 

```php
 public function get_user($id = false)
    {
        if ($id === false) {
        return $this->findAll();
        }
        return $this->getWhere(['user_id' => $id]);
    }
```

## 2. Membuat Controller User

Membuat controller user disini berfungsi untuk menampilkan halaman user. Tambahkan kode berikut ini pada file ``` User ``` yang terdapat di direktoti ``` App/Controller```.

```php
 public function index()
   {
      $model = new M_user();
      $data['user'] = $model->get_user();

      return view('user_view', $data);
   }
```

Pada kode diatas terdapat kode ``` $data['user'] ``` yabg dimana ``` $data ``` adalah parameter, dan ``` user ``` adalah variable yang data nya dapat ditambah

## 3. Membuat Halaman User

Membuat halaman untuk menampilkan data user. Modifikasi lah kode pada file ``` user_view ``` yang terdapat di direktori ```App/Views``` sehingga menjadi seperti berikut : 

```php html
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
   <link rel="stylesheet" href="<?= base_url('css/user-view.css')?>">
   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>

   <script>
      $(function() {
         $('#save').click(function() {
            $('#myForm').submit()
            $('#tambahdata').modal('hide')
         })
      })
   </script>

   <title>User</title>
</head>

<body>

   <div class="container  mt-3">
      <h1>Hello, Admin</h1>
      <a class="btn btn-primary" href="/user/tambahdata" role="button">Tambah Data</a>
      <table class="table mt-3">
         <thead class="thead-light">
            <tr>
               <th scope="col">user_id</th>
               <th scope="col">user_nama</th>
               <th scope="col">user_email</th>
               <th scope="col">Aksi</th>
            </tr>
         </thead>
         <tbody>
            <?php foreach ($user as $row) : ?>
               <tr>
                  <td><?= $row['user_id']; ?></td>
                  <td><?= $row['user_nama']; ?></td>
                  <td><?= $row['user_email']; ?></td>
                  <td>
                     <a class="btn btn-success" href="/user/edit/<?= $row['user_id']; ?>" role="button">Edit</a>
                     <a class="btn btn-danger text-white" onclick="hapusData(<?= $row['user_id']; ?>)" role="button">Delete</a>
                  </td>
               </tr>
            <?php endforeach; ?>
         </tbody>
      </table>

      <a class="btn btn-primary" href="<?= base_url('login/logout'); ?>" role="button">Logout</a>
   </div>

   <script>
      function hapusData(id) {
         message = confirm('are sure want to delete this data ?')

         if (message) {
            window.location.href = ("<?= base_url('user/delete'); ?>") + "/" + id
         } else return false
      }
   </script>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>

</html>
```

Kode diatas akan menampilkan view yang terdapat button untuk CRUD. Kode diatas pada button terdapat
```href="/user/tambahdata"``` yang dimana ketika trigger button tersebut jika di klik akan menuju ke controller ``` user ``` dan memanggil fungsi ``` tambahData```. Selain itu ada button lagi yang terdapat```href="/user/edit"``` yang dimana ketika trigger button tersebut jika di klik akan menuju ke controller ``` user ``` dan memanggil fungsi ```edit```. 

Perhatikan kode dibawah ini

```javascript
<script>
      function hapusData(id) {
         message = confirm('are sure want to delete this data ?')

         if (message) {
            window.location.href = ("<?= base_url('user/delete'); ?>") + "/" + id
         } else return false
      }
   </script>
```

Kode diatas merupakan fungsi untuk menghapus data yang dimana akan muncul alert apakah kita yakin untuk menghapus data tersebut atau tidak, apabila user yakin menghapus data, maka akan diarahkan ke controller ``` user``` yang memanggil fungsi ``` delete```, dan apabila user tidak jadi menghapus data, maka alert nya akan tertutup atau hilang.

## 4. Membuat Halaman Tambah Data

Membuat halaman untuk menampilkan halaman tambah_data. Buatlah kode pada file ```tambah_data``` yang terdapat di direktori ```App/Views``` sehingga menjadi seperti berikut : 

```php
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
   <link rel="stylesheet" href="<?= base_url('css/login.css')?>">
   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <title>Tambah Data</title>
</head>

<body>
<form class="form-signin card card-primary" action="/user/save" method="POST">
  		<div class=" text-center mb-4">
    		
    		<h1>Tambah Data</h1>
   
  		</div>
		
  		<div class="form-label-group">
         <input type="text" class="form-control" name="user_id" placeholder="Id">
    		<label for="inputEmail">User id</label>
  		</div>
		
  		<div class="form-label-group">
        <input type="text" class="form-control" name="user_nama" placeholder="Nama"> 
    		<label for="inputPassword">Nama</label>
        </div>
       
      <div class="form-label-group">
         <input type="text" class="form-control" name="user_email" placeholder="Email">
    		<label for="inputEmail">Email</label>
        </div>
      
        <div class="form-label-group">
         <input type="text" class="form-control" name="user_password" placeholder="Password">
    		<label for="inputEmail">Password</label>
  		</div>
  		
		<br>  
  		<button class="btn btn-lg btn-primary btn-block" type="submit">Submit</button>
		<br>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>

</html>
```

Pada kode tag form diatas terdapat ```action="/user/updateData method="POST```
yang dimana akan mengarahkan ke controller ```user``` dan memanggil  fungsi ```updateData```, untuk method ```POST``` berfungsi untuk mengirim data

## 5. Membuat Fungsi Untuk Menambah Data Pada Model

Agar dapat menambah data, maka kita harus membuat fungsi ```saveUser``` untuk menyimpan data user yang ditambahkan. Modifikasilah file ```M_user``` pada direktori ```App/Models``` dan tambahkan kode berikut ini :

```php
public function saveUser($data)
	{
		$query = $this->db->table($this->table)
			->insert($data);
		return $query;
	}

```

## 6.  Membuat Fungsi Untuk Menghapus Data Dan Tambah Data Pada Model

Buatlah fungsi ```deleteUser``` pada ```M_user``` dengan kode seperti berikut ini : 

```php
public function deleteUser($id)
	{
		$query = $this->db->table($this->table)
			->delete(['user_id' => $id]);
		return $query;
	}
public function updateUser($data, $id)
	{
		return $this->db->table('user')->update($data, ['user_id' => $id]);
	}
```

## 7. Membuat Fungsi Tambah Data Di Controller User

Tambahkan fungsi tambah data dengan seperti kode dibawah ini : 

```php
public function tambahdata()
   {
      echo view('view_tambah_data');
   }

   public function save()
   {
      $model = new M_user();
      $data = [
         'user_nama' => $this->request->getPost('user_nama'),
         'user_email' => $this->request->getPost('user_email')
      ];
      $model->saveUser($data);
      return redirect()->to('/user');
   }
``` 

## 8. Membuat Fungsi Delete Dan Update Pada Controller

Buatlah fungsi ```delete``` pada Controller User dengan kode seperti berikut : 

```php
public function delete($id)
   {
      $model = new M_user();
      $model->deleteUser($id);
      return redirect()->to('/user');
   }
public function edit($id)
   {
      $model = new M_user();
      $data['user'] = $model->get_user($id)->getRow();
      return view('user_view_edit', $data);
   }

   public function updateData()
   {
      $model = new M_user();
      $id = $this->request->getPost('user_id');
      $data = [
         'user_nama' => $this->request->getPost('user_nama'),
         'user_email' => $this->request->getPost('user_email')
      ];
      $model->updateUser($data, $id);
      return redirect()->to('/user');
   }
```

Pada kode diatas terdapat kdoe ```return redirect()->to(base_url('user'));``` yang berfungsi untuk masuk ke halaman user ketika berhasil login.

# Hasilnya 

![1](https://user-images.githubusercontent.com/62317015/87776579-362cca80-c852-11ea-9d5c-d2714e006649.PNG)
![2](https://user-images.githubusercontent.com/62317015/87776586-388f2480-c852-11ea-9d24-b51488077841.PNG)
![3](https://user-images.githubusercontent.com/62317015/87776590-39c05180-c852-11ea-8725-a4b095195028.PNG)
![4](https://user-images.githubusercontent.com/62317015/87776594-3a58e800-c852-11ea-8a0e-061dcc6b2c00.PNG)
![5](https://user-images.githubusercontent.com/62317015/87776596-3b8a1500-c852-11ea-80ba-6e59602ec1d1.PNG)
![6](https://user-images.githubusercontent.com/62317015/87776599-3c22ab80-c852-11ea-87cf-5a3da31b8cd2.PNG)
![7](https://user-images.githubusercontent.com/62317015/87776605-3d53d880-c852-11ea-8165-7dd56765f8bc.PNG)
![8](https://user-images.githubusercontent.com/62317015/87776610-3e850580-c852-11ea-8b59-5d81102163a8.PNG)
![9](https://user-images.githubusercontent.com/62317015/87776616-404ec900-c852-11ea-83ac-161f759a9751.PNG)
![10](https://user-images.githubusercontent.com/62317015/87776575-34630700-c852-11ea-8fa5-857f3f2e6379.PNG)
