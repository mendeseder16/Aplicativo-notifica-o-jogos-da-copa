# Aplicativo-notifica-o-jogos-da-copa

Aqui está um exemplo básico de como definir a estrutura do seu aplicativo Android para listar e notificar os jogos do Brasil na Copa do Mundo, usando algumas das melhores práticas do Android Jetpack.

# 1. Model Class - Jogo.kt
```kotlin
data class Jogo(
    val id: Int,
    val time1: String,
    val time2: String,
    val data: String,
    val hora: String
)
```

# 2. ViewModel - JogoViewModel.kt
```kotlin
import androidx.lifecycle.LiveData
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.launch

class JogoViewModel(private val repository: JogoRepository) : ViewModel() {

    val jogos: LiveData<List<Jogo>> = repository.getAllJogos()

    fun adicionarJogo(jogo: Jogo) {
        viewModelScope.launch {
            repository.adicionarJogo(jogo)
        }
    }
}
```

# 3. Adapter - JogoAdapter.kt
```kotlin
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView

class JogoAdapter(private val jogos: List<Jogo>) : RecyclerView.Adapter<JogoAdapter.JogoViewHolder>() {

    inner class JogoViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        val time1: TextView = itemView.findViewById(R.id.time1)
        val time2: TextView = itemView.findViewById(R.id.time2)
        val data: TextView = itemView.findViewById(R.id.data)
        val hora: TextView = itemView.findViewById(R.id.hora)
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): JogoViewHolder {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.item_jogo, parent, false)
        return JogoViewHolder(view)
    }

    override fun onBindViewHolder(holder: JogoViewHolder, position: Int) {
        val jogo = jogos[position]
        holder.time1.text = jogo.time1
        holder.time2.text = jogo.time2
        holder.data.text = jogo.data
        holder.hora.text = jogo.hora
    }

    override fun getItemCount(): Int = jogos.size
}
```

# 4. Layout do Item - item_jogo.xml
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <TextView
        android:id="@+id/time1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

    <TextView
        android:id="@+id/time2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

    <TextView
        android:id="@+id/data"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

    <TextView
        android:id="@+id/hora"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
</LinearLayout>
```

# 5. Activity - MainActivity.kt
```kotlin
import android.os.Bundle
import androidx.activity.viewModels
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView

class MainActivity : AppCompatActivity() {

    private lateinit var recyclerView: RecyclerView
    private lateinit var adapter: JogoAdapter
    private val viewModel: JogoViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        recyclerView = findViewById(R.id.recyclerView)
        recyclerView.layoutManager = LinearLayoutManager(this)

        viewModel.jogos.observe(this, { jogos ->
            adapter = JogoAdapter(jogos)
            recyclerView.adapter = adapter
        })
    }
}
```

# 6. Configuração do Banco de Dados (Room)
Adicione as dependências no `build.gradle`:
```groovy
implementation "androidx.room:room-runtime:2.5.0"
kapt "androidx.room:room-compiler:2.5.0"
```

# 7. Notificação (exemplo)
Para implementar notificações locais:
```kotlin
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import androidx.core.app.NotificationCompat

fun enviarNotificacao(context: Context, jogo: Jogo) {
    val intent = Intent(context, MainActivity::class.java)
    val pendingIntent = PendingIntent.getActivity(context, 0, intent, 0)

    val notificationManager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager

    val channelId = "jogos_channel"
    val channelName = "Notificações de Jogos"

    if (android.os.Build.VERSION.SDK_INT >= android.os.Build.VERSION_CODES.O) {
        val channel = NotificationChannel(channelId, channelName, NotificationManager.IMPORTANCE_HIGH)
        notificationManager.createNotificationChannel(channel)
    }

    val notification = NotificationCompat.Builder(context, channelId)
        .setSmallIcon(R.drawable.ic_notification)
        .setContentTitle("${jogo.time1} vs ${jogo.time2}")
        .setContentText("Jogo em: ${jogo.data} às ${jogo.hora}")
        .setContentIntent(pendingIntent)
        .setAutoCancel(true)
        .build()

    notificationManager.notify(jogo.id, notification)
}
```

# Conclusão
Esses blocos de código fornecem uma base sólida para o seu aplicativo de listagem e notificações dos jogos do Brasil na Copa do Mundo. Articule cada parte e refine conforme necessário. 
