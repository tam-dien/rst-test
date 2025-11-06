.. file-id: 15357
.. generated: 2025-11-06T03:45:03.732523Z

Directive Stress Suite
======================

.. code-block:: yaml

    key: value

.. separator: 2

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: text

    console.log("hello")
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_21.png
    :align: center
    :width: 480px

    Sample caption.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_60.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.

.. separator: 6

.. image:: /images/example_9.png
    :alt: figure
    :align: center
    :width: 50%
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_65.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_38.png
    :align: center
    :width: 120px

    Test only.
.. figure:: /images/fig_52.png
    :align: center
    :width: 240px

    Sample caption.

.. separator: 9

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px
.. figure:: /images/fig_24.png
    :align: left
    :width: 240px

    Performance case.

.. separator: 1

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. code-block:: python

    print('hello')
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
