Для работы с терраформ в директории terraform создайте файл terraform.tfvars, в
котором определите ваши переменные.
Значения в кавычках подставьте свои. 
{code}
project = "infra-179015"
public_key_path = "~/.ssh/appuser.pub"
disk_image = "reddit-base-1504648286"
public_key_path = "~/.ssh/appuser"
{\code}