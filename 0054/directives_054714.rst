.. file-id: 54714
.. generated: 2025-11-06T03:45:10.940890Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_10.png
    :align: left
    :width: 480px

    Test only.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. figure:: /images/fig_25.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.

.. separator: 4

.. figure:: /images/fig_90.png
    :align: right
    :width: 75%

    Caption with *emphasis*.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_59.png
    :align: left
    :width: 50%

    Test only.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_53.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. figure:: /images/fig_13.png
    :align: right
    :width: 120px

    Demo figure.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_54.png
    :align: center
    :width: 75%

    Demo figure.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 7

.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 75%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_30.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 5

.. code-block:: bash

    echo hello
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_94.png
    :align: left
    :width: 50%

    Performance case.

.. separator: 6

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: bash

    echo hello
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
.. code-block:: json

    { "k": "v" }

.. separator: 1

.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.

.. separator: 1

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
