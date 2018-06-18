Tere Tulemast, TeamPurple "Andmebaaside" äppi wiki lehele.

See klass teeb seda et kui paned appi tööle siis kohe alguses lööb ette appi logo mis on 4 sekuntit ees.


public class LogoActivity extends AppCompatActivity {
    private static int SPLASH_TIME_OUT = 4000;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_logo);

        new Handler().postDelayed(new Runnable() {
            @Override
            public void run() {
                Intent intent = new Intent(getApplicationContext(), LoginActivity.class);
                startActivity(intent);
                finish();
            }
        }, SPLASH_TIME_OUT);

See klass tähendab seda et ta lööb ekraanil ette selle et kas sa teed uue kasutaja logid oma olemasoleva kasutajaga kohe sisse või siis sa saad valida et teed omale uue kasutaja ning seal valikus veel et saad oma passwordi ära vahetada.

public class LoginActivity extends AppCompatActivity {

    EditText epost, salasõna;
    Button btn_login;
    TextView registreeri, unustatud, katse;

    int loendaja = 3;
    private FirebaseAuth firebaseAuth;
    private ProgressDialog progressDialog;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_login);

        epost = findViewById(R.id.epost);
        salasõna = findViewById(R.id.password);
        btn_login = findViewById(R.id.btnlogin);
        registreeri = findViewById(R.id.registreeri);
        unustatud = findViewById(R.id.unustatud);
        firebaseAuth = FirebaseAuth.getInstance();
        progressDialog = new ProgressDialog(this);

        FirebaseUser kasutaja = firebaseAuth.getCurrentUser();
        if (kasutaja != null){
            finish();
            startActivity(new Intent(LoginActivity.this, UserProfileActivity.class));
        }

        btn_login.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                valideeri (epost.getText().toString(), salasõna.getText().toString());
            }
        });
        registreeri.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent registreerimine = new Intent(LoginActivity.this, RegisterActivity.class);
                startActivity(registreerimine);

            }
        });
        unustatud.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent unustatud_sala = new Intent(LoginActivity.this, PasswordActivity.class);
                startActivity(unustatud_sala);
            }
        });

    }
    private void valideeri (String epost, String salasõna){
        progressDialog.setMessage("Andmed edastatakse, Palun oodake");
        progressDialog.show();
        firebaseAuth.signInWithEmailAndPassword(epost, salasõna).addOnCompleteListener(new OnCompleteListener<AuthResult>() {
            @Override
            public void onComplete(@NonNull Task<AuthResult> task) {
                if (task.isSuccessful()){
                    progressDialog.dismiss();
                    kontrolliEposti();
                }
                else {
                    teade("Sisselogimine ei õnnestunud");
                    if (loendaja < 3){
                        katse.setText("Võimalusi on " + String.valueOf(loendaja));
                    }
                    if (loendaja == 0){
                        btn_login.setEnabled(false);
                        katse.setText("Kontakteeruge Adminniga");
                    }
                }
            }
        });

    }
    private void kontrolliEposti(){
        FirebaseUser firebaseUser = firebaseAuth.getInstance().getCurrentUser();
        boolean epostiKontroll = firebaseUser.isEmailVerified();
        if (epostiKontroll){
            finish();
            startActivity(new Intent(LoginActivity.this, UserProfileActivity.class));
        }
        else {
            teade ("Kinnitage E-Mail");
        }
    }
    public void teade(String message){
        Toast.makeText(this, message, Toast.LENGTH_SHORT).show();
    }
}

Selles klassis sa saad luua kasutaja kus sa pead sisestama oma eesnime perekonna nime emaili ja password. Saab ka läbi selle sama emaili resetida password.

public class RegisterActivity extends AppCompatActivity {

    EditText eesNimi, pereNimi, epost, salasõna;
    Button btnregister, btn_pilt;


    private FirebaseAuth firebaseAuth;
    private ProgressDialog progressDialog;
    String _eesnimi, _perenimi, _epost, _salasõna;

    ImageView profiilipilt;
    private StorageReference storageReference;
    private static final int CAMERA_REQUEST_OUT = 1;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_register);


        profiilipilt = findViewById(R.id.profile_pic);
        btn_pilt = findViewById(R.id.btnlisa);
        eesNimi = findViewById(R.id.eesNimi);
        pereNimi = findViewById(R.id.pereNimi);
        epost = findViewById(R.id.epost);
        salasõna = findViewById(R.id.password);
        btnregister = findViewById(R.id.btnRegister);
        progressDialog = new ProgressDialog(this);
        firebaseAuth = FirebaseAuth.getInstance();
        storageReference = FirebaseStorage.getInstance().getReference();
        btn_pilt.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent pilt = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
                startActivityForResult(pilt, CAMERA_REQUEST_OUT);
            }
        });

        btnregister.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (valideeri()){
                    String k_epost = epost.getText().toString().trim();
                    String k_salasõna = salasõna.getText().toString().trim();
                    firebaseAuth.createUserWithEmailAndPassword(k_epost, k_salasõna).addOnCompleteListener(new OnCompleteListener<AuthResult>() {
                        @Override
                        public void onComplete(@NonNull Task<AuthResult> task) {
                            if (task.isSuccessful()){
                                progressDialog.setMessage("Andmete üleandmine võtab aega," + "Palun oodake");
                                progressDialog.show();
                                pildiUpload();
                                saadaEpostiKinnitus();
                            }
                            else {
                                if (task.getException()instanceof FirebaseAuthInvalidUserException){}
                            }
                        }
                    });
                }
 