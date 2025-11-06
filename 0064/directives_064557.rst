.. file-id: 64557
.. generated: 2025-11-06T03:45:13.428914Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_59.png
    :align: center
    :width: 50%

    Sample caption.
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 240px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: json

    { "k": "v" }

.. separator: 8

.. code-block:: json

    { "k": "v" }

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_65.png
    :align: center
    :width: 50%

    Demo figure.
.. code-block:: json

    { "k": "v" }
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 480px
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.

.. separator: 6

.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 120px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: bash

    echo hello
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 480px
.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 50%
.. figure:: /images/fig_30.png
    :align: left
    :width: 240px

    Test only.
.. figure:: /images/fig_28.png
    :align: center
    :width: 480px

    Test only.

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_58.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. note::

    Curabitur sodales ligula in libero.
.. admonition:: Heads up
