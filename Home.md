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
yang dimana akan mengarahkan ke controller ```user``` dan memanggil  fungsi ```updateData```, untuk method ```POST