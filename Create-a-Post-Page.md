//so I say new page thing but i just mean new class that opens in a new page thing - skype me if you have no idea what im talking about

//THE XML
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.pi314.createpostscreen.MainActivity">

    <TextView
        android:text="  Write your post "
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/writepost"
        android:textAppearance="@style/TextAppearance.AppCompat.Display2"
        android:layout_alignParentTop="true"
        android:layout_alignParentLeft="true"
        android:layout_alignParentStart="true" />

    <TextView
        android:text="Share what you're doing to find the Silver Lining"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="23dp"
        android:id="@+id/write.subtitle"
        android:textAppearance="@style/TextAppearance.AppCompat.Body2"
        android:layout_below="@+id/writepost"
        android:layout_centerHorizontal="true" />

    <Button
        android:text="Submit!"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/post_button"
        android:layout_alignParentBottom="true"
        android:layout_alignRight="@+id/write.subtitle"
        android:layout_alignEnd="@+id/write.subtitle"
        android:layout_marginBottom="23dp" />

    <EditText
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:ems="10"
        android:id="@+id/postbox"
        android:inputType="textMultiLine"
        android:layout_below="@+id/write.subtitle"
        android:layout_alignParentLeft="true"
        android:layout_alignParentStart="true"
        android:layout_above="@+id/button" />

    <EditText
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:inputType="textPersonName"
        android:ems="10"
        android:id="@+id/createpostuser"
        android:layout_alignBaseline="@+id/button"
        android:layout_alignBottom="@+id/button"
        android:layout_alignParentLeft="true"
        android:layout_alignParentStart="true"
        android:layout_marginLeft="11dp"
        android:layout_marginStart="11dp"
        android:hint="Username" />
</RelativeLayout>


//MAIN ACTIVIT.java ---- new section

package com.example.pi314.createpostscreen;

import android.content.Context;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {
    EditText WRITER_NAME, POST_TEXT;
    String writer_name, post_text;
    Button POST;
    Context ctx = this;

    @Override
    protected void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        WRITER_NAME = (EditText) findViewById(R.id.createpostuser);
        POST_TEXT = (EditText) findViewById(R.id.postbox);
        POST = (Button) findViewById(R.id.post_button);
        POST.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                writer_name = WRITER_NAME.getText().toString();
                post_text = POST_TEXT.getText().toString();

                if (!(post_text.equals(writer_name)))
                {
                    DatabaseOperations DB = new DatabaseOperations(ctx);
                    DB.putInformation(DB, writer_name, post_text);
                    Toast.makeText(getBaseContext(), "Posted Successfully!", Toast.LENGTH_LONG).show();
                    finish();
                }
            }
        });
    }
}


//DATABASEOPERATIONS.java -- new page/file thingy

package com.example.pi314.createpostscreen;

import android.content.ContentValues;
import android.content.Context;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;
import android.util.Log;


/**
 * Created by Pi314 on 17/03/2017.
 */

import com.CreatePostScreen.PostData.TableInfo;


public class DatabaseOperations extends SQLiteOpenHelper {

    public static final int database_version = 1;
    public String  CREATE_QUERY = " CREATE TABLE  "+ PostData.TableInfo.TABLE_NAME+" ( " + PostData.TableInfo.WRITER_NAME+
            "  TEXT, "+ PostData.TableInfo.POST_TEXT+" TEXT  );";

    public DatabaseOperations(Context context) {
            super(context, PostData.TableInfo.DATABASE_NAME, null, database_version);
            Log.d("Database operations", "Database created");
    }
    @Override
    public void onCreate(SQLiteDatabase sdb){

        sdb.execSQL(CREATE_QUERY);
        Log.d("Database operations", "Table created");

    }

    @Override
    public void onUpgrade(SQLiteDatabase arg0, int arg1, int arg2){

    }
    public void putInformation(DatabaseOperations dop,String writer,String post)
    {
        SQLiteDatabase SQ = dop.getWritableDatabase();
        ContentValues cv = new ContentValues();
        cv.put(PostData.TableInfo.WRITER_NAME, writer);
        cv.put(PostData.TableInfo.POST_TEXT, post);
        long k = SQ.insert(PostData.TableInfo.TABLE_NAME, null, cv);
        Log.d("Database operations", "One row inserted");




    }


}


//POSTDATA.java --- new page thingy
package com.example.pi314.createpostscreen;

/**
 * Created by Pi314 on 7/03/2017.
 */

import android.provider.BaseColumns;

public class PostData {
    public PostData()
    {

    }

    public static abstract class TableInfo implements BaseColumns
    {
     public static final String WRITER_NAME = "writer_name";
     public static final String POST_TEXT = "post_text";
     public static final String DATABASE_NAME = "created_posts";
     public static final String TABLE_NAME = "post_info";
    }

}

