.. file-id: 20612
.. generated: 2025-11-06T03:45:04.738431Z

Directive Stress Suite
======================

.. figure:: /images/fig_22.png
    :align: left
    :width: 75%

    Sample caption.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_28.png
    :align: center
    :width: 75%

    Demo figure.

.. separator: 10

.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 120px

.. separator: 4

.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_67.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.

.. separator: 1

.. figure:: /images/fig_50.png
    :align: right
    :width: 120px

    Caption with *emphasis*.

.. separator: 10

.. figure:: /images/fig_82.png
    :align: left
    :width: 50%

    Test only.
.. figure:: /images/fig_76.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 50%

.. separator: 8

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. figure:: /images/fig_56.png
    :align: left
    :width: 50%

    Test only.
.. figure:: /images/fig_30.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 5

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 120px
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_28.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 240px
.. code-block:: bash

    echo hello
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
